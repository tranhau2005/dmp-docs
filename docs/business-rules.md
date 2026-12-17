# Business rules

> **Owner-approved source:** `bao-cao.tex` (revision 2026-10-27). Precedence: `bao-cao.tex` (business rules) = `schema.dbml` (structure) > `docs/agent-guide.md` (conventions) > `kiro-system-architecture-handoff.md` (history), per review feedback §0.1. Later owner decisions supersede conflicting earlier rules; citations identify the applicable source. No personal records are reproduced.

## Permission matrix

| Function | ADMIN | DRIVER | CUSTOMER |
|---|---|---|---|
| Driver profile | All | View own profile | None |
| Edit contact information | All | Own profile | None |
| Change employment status | Yes | No | No |
| Submit and approve leave | Approve | Submit own | No |
| Manage customers | All | No | Own profile |
| Create/view bookings | All | Assigned bookings | Own bookings |
| Assign drivers | Yes | No | No |
| Manage timekeeping | Yes | View own | No |
| View/print income | All | Own | No |
| Calculate/finalize payroll | Yes | No | No |
| Permissions and reports | Yes | No | No |

The server checks the active account, role, and record scope for each operation. Drivers cannot change `driver_id` to access another driver's records; customers can only view their own bookings. No one may approve their own leave request. Driver-editable fields exclude driver code, employment status, and role. On account lock, revoke existing sessions or re-check authorization on the next request. Passwords are stored only as hashes; CCCD and salary data are returned only to authorized users. [Source: report, §2.4, “Ma trận quyền nghiệp vụ”; §3.6.4.]

The permission catalog grants these functions to ADMIN and MANAGER, but not DRIVER or CUSTOMER. Advanced booking search is also restricted to ADMIN and MANAGER. [Source: owner decision 2026-12-15; dmp-api PR #38.]

| Function | Permission code | ADMIN | MANAGER | DRIVER | CUSTOMER |
|---|---|---|---|---|---|
| Manage supplies and stock documents | `stock.manage` | Yes | Yes | No | No |
| View financial and driver reports | `finance.view` | Yes | Yes | No | No |

## Table rules (23 tables)

1. **`accounts`** — DRIVER accounts require `driver_id`; CUSTOMER accounts require `customer_id`; ADMIN accounts link to neither. A CHECK ensures the account links only to the profile matching its role. Customers need a CUSTOMER account to create and track bookings; ADMIN may enter a booking for a customer. Account lock status is independent of employment status. At a future RESIGN effective time, reject login and refresh when RESIGNED is effective and run a daily job to close `driver_vehicles` assignments (OWNER-APPROVED: Q6). [Source: report, §3.3, table `accounts`; §3.6.3; OWNER-APPROVED: Q6.]
2. **`areas`** — A driver's area reflects the current assignment. Historical area reporting is outside the design. [Source: report, §3.3, table `areas`.]
3. **`drivers`** — Date of birth precedes start date. Current employment status is derived from `employment_history`, not duplicated here. Drivers may edit only permitted contact fields. `education_level` uses these controlled codes: THCS, THPT, TRUNG_CAP, CAO_DANG, DAI_HOC, SAU_DAI_HOC, KHAC. [Source: report, §3.3, table `drivers`; OWNER-APPROVED: Q10.]
4. **`employment_history`** — A driver's intervals do not overlap; status coverage is continuous from start date; `valid_to > valid_from` when set; at most one interval is open. A time-limited approved leave splits WORKING and creates the return interval. A resignation creates open-ended RESIGNED. The source request must belong to the same driver. Approved request mapping: ANNUAL → ON_LEAVE; SICK → SICK; LONG → LONG_LEAVE; SUSPEND → SUSPENDED; RESIGN → RESIGNED. LOCKED is not an employment status. [Source: report, §3.3, table `employment_history`; §3.6.2–§3.6.3.]
5. **`driver_licenses`** — `expires_on >= issued_on` when present. Validate license eligibility when assigning a vehicle; do not infer legal requirements from license-class codes. [Source: report, §3.3, table `driver_licenses`.]
6. **`vehicles`** — A vehicle may be assigned to different drivers in separate time intervals. [Source: report, §3.3, table `vehicles`.]
7. **`driver_vehicles`** — `valid_to > valid_from`; intervals cannot overlap for either a driver or a vehicle. [Source: report, §3.3, table `driver_vehicles`; §3.6.2.]
8. **`customers`** — Do not delete a customer with bookings. Phone remains unique across the whole table, including archived records (OWNER-APPROVED: Q8). [Source: report, §3.3, table `customers`; OWNER-APPROVED: Q8.]
9. **`bookings`** — PENDING has no `driver_id`; ASSIGNED, IN_PROGRESS, and COMPLETED require one. `completed_at` is present iff status is COMPLETED; `cancelled_at` is present iff CANCELLED. Every booking has a non-null `fare_amount` from creation: until a fare table exists, the server generates a random fare from 30,000 to 500,000 VND inclusive, in multiples of 1,000 VND. The client does not supply the fare at creation, and it remains fixed through status transitions; completion requires no fare entry. A legacy `fare_amount` sent with a transition is ignored. Flow: PENDING → ASSIGNED → IN_PROGRESS → COMPLETED; PENDING or ASSIGNED may transition to CANCELLED; COMPLETED and CANCELLED are final. Cancellation creates no payable trip. Each completed booking is counted once in the local month of `completed_at`. The server validates state transitions. DRIVER may transition their own booking to IN_PROGRESS/COMPLETED; ADMIN may transition any booking (OWNER-APPROVED: Q1). Cancellation is supported only from PENDING/ASSIGNED (OWNER-APPROVED: Q2). [Source: report, §3.3, table `bookings`; §3.7.2; OWNER-APPROVED: Q1, Q2; owner decision 2026-12-17.]
10. **`leave_requests`** — PENDING has no decision fields; APPROVED/REJECTED require `decided_by` and `decided_at`. `end_date >= start_date`; RESIGN has no `end_date`. Do not approve overlapping leave periods. SUSPEND is applied directly by ADMIN (`source_request_id = NULL`); retain SUSPEND in `leave_requests` only for compatibility (OWNER-APPROVED: Q4). [Source: report, §3.3, table `leave_requests`; OWNER-APPROVED: Q4.]
11. **`leave_actions`** — Keep the action log immutable. Write the action and request decision in one transaction. SUBMIT actor is the request owner. Only ADMIN may APPROVE/REJECT, once, while PENDING; reject requires a comment. The decision flow is PENDING → APPROVED or REJECTED. Lock the request row and verify role and pending status. Approval updates the request, action log, and employment intervals in one transaction. Future requests create only future intervals; a leave ending on day 12 is effective through 00:00 on day 13. RESIGN creates no return interval, closes open vehicle assignments, and disables the account at its effective time. Block approval if it conflicts with an approved future request. A conflicting activity session must be resolved before payroll; do not silently delete it or create an automatic deduction. Withdrawal or post-approval edits need a separate workflow. [Source: report, §3.3, table `leave_actions`; §3.6.3.]
12. **`work_schedule`** — `planned_minutes` is 1–1440; `(driver_id, work_date)` is unique. No schedule means no expected activity under this model; absence of a session alone is not a violation. [Source: report, §3.3, table `work_schedule`.]
13. **`activity_sessions`** — A session belongs to one local calendar day in `Asia/Ho_Chi_Minh`; overnight work must be split, allowing an end exactly at 00:00 next day. `ended_at > started_at`; same-driver sessions cannot overlap; at most one session may be open. Open sessions cannot enter a finalized payroll period. Duration is measured in minutes; sum at source precision and round the total to two decimals. Count distinct positive-duration days, not sessions. `source_key` is a client-generated UUID idempotency key for driver app check-in/out (OWNER-APPROVED: Q3). [Source: report, §3.3, table `activity_sessions`; §3.7.1; OWNER-APPROVED: Q3.]
14. **`income_policies`** — One policy per driver/month; month is always day 1; base and trip rate are nonnegative. Store only formula inputs. Do not change a policy referenced by finalized payroll. [Source: report, §3.3, table `income_policies`; §3.7.2–§3.7.3.]
15. **`payroll_periods`** — One period per month; month is day 1. DRAFT has no finalizer/time; FINALIZED requires both. Finalize the whole period in one transaction after validating data and all payroll rows for drivers with activity in the period. [Source: report, §3.3, table `payroll_periods`; §3.7.3.]
16. **`payrolls`** — Unique per `(period_id, driver_id)` and `policy_id`; policy must match both driver and period month, and each policy attaches to at most one payroll. `trip_amount = completed_bookings × trip_rate`; counts and components are nonnegative; net follows the formula below. Do not finalize if `net_amount < 0`; resolve the data rather than clamp to zero. After finalization, payroll and source data affecting it cannot be changed. [Source: report, §3.3, table `payrolls`; §3.6.2–§3.7.3.]
17. **`payroll_adjustments`** — `amount > 0`; type determines whether it adds or subtracts. Payroll component totals equal the sums of detail rows by type and are recalculated transactionally before finalization. Do not apply the details a second time when printing. [Source: report, §3.3, table `payroll_adjustments`; §3.7.2–§3.7.3.]
18. **`driver_pii_audits`** — Profile reads and updates of driver PII are audited with actor, driver, action (READ or UPDATE), field names only, and UTC time. Only ADMIN may query the audit log. Retention and value masking are open owner decisions; the temporary assumption is to retain records indefinitely and store field names only, never values. [Source: owner decision 2026-11-22; dmp-api PR #35.]
19. **`supplies`** — Vehicle supplies include parts and fuel. Supply codes are unique; stock on hand cannot be negative. Archive supplies instead of deleting them; archived supplies cannot be used in new stock documents. [Source: owner decision 2026-12-15; dmp-api PR #38.]
20. **`stock_receipts`** — A receipt and its lines increase stock in the same transaction. Recorded receipts are immutable; corrections require a new adjustment document, for which a separate workflow is needed. The receipt total is the sum of individually rounded line amounts. [Source: owner decision 2026-12-15; dmp-api PR #38.]
21. **`stock_receipt_lines`** — Each supply appears at most once per receipt; quantity must be positive and unit cost nonnegative. Calculate each line as quantity × unit cost, rounded to whole VND using ROUND_HALF_UP before summing the receipt total. [Source: owner decision 2026-12-15; dmp-api PR #38.]
22. **`stock_issues`** — An issue identifies one vehicle and decreases stock in the same transaction as its lines. Recorded issues are immutable; corrections require a new adjustment document, for which a separate workflow is needed. Reject an issue that would make stock negative with HTTP 409 `INSUFFICIENT_STOCK`, listing every insufficient line with its zero-based request index, supply, requested quantity, and available quantity in the common error envelope. [Source: owner decision 2026-12-15; dmp-api PR #38.]
23. **`stock_issue_lines`** — Each supply appears at most once per issue and quantity must be positive. [Source: owner decision 2026-12-15; dmp-api PR #38.]

### Cross-table integrity and deletion

Use `ON DELETE RESTRICT` (or equivalent) for historical business relationships; do not cascade-delete drivers, activity, leave requests, or payroll. Soft archive existing profiles and disable accounts. Archiving does not make a driver RESIGNED: resignation requires an effective RESIGNED employment interval. [Source: report, §3.6.1.]

Prevent time interval overlaps with exclusion constraints or transactionally locked triggers; UI-only checks are insufficient for concurrent writes. Check employment-history continuity separately because overlap checks do not detect gaps. `payrolls.policy_id` must match the driver's policy and the period month; a single-column FK alone does not guarantee this. `UNIQUE(policy_id)` ensures each policy is attached to at most one payroll. [Source: report, §3.6.1–§3.6.2.]

## Timekeeping and payroll

For each closed session, duration is `(ended_at - started_at)` in minutes. Monthly completed trips are bookings assigned to the driver and completed in the local month of `completed_at`; sessions are not a trip source. Sum duration at original precision, then round the aggregate to two decimals. [Source: report, §3.7.1.]

Approved leave days count scheduled days covered by approved ANNUAL, SICK, LONG, or SUSPEND requests; post-resignation days are not leave. Unexcused absence counts scheduled days when the driver is WORKING, has no activity, and has no approved leave. A day with neither schedule nor activity is unregistered, not an unexcused absence. These metrics do not calculate deductions; every deduction needs a reasoned `payroll_adjustments` entry. Leave is date-based, not half-day/hour-based. [Source: report, §3.7.1.]

**Net formula:** `net = B + C*R + T + A - D`, where B is monthly base, C is completed assigned bookings, R is per-trip rate, and T/A/D are sums of BONUS/ALLOWANCE/DEDUCTION adjustments. The trip rate applies uniformly to the driver throughout the month. Do not add detail rows twice in reports. Only COMPLETED bookings count. [Source: report, §3.7.2.]

### Six-step period lifecycle

1. Create a DRAFT period and include drivers with work time or business activity in the month, including drivers who left mid-month.
2. Verify each driver has a policy; no open sessions, overlapping/duplicate sessions, or leave/activity conflicts remain.
3. Aggregate activity and COMPLETED bookings; snapshot policy, trip count, driver code, and driver name into payroll.
4. Enter justified bonuses, allowances, and deductions; recalculate components and net. Draft recalculation replaces the row by `(period, driver)`, never duplicates it.
5. Lock the period and related data in one transaction, recheck conditions and totals, record finalizer/time, and set FINALIZED.
6. Prevent edits/deletes to finalized payroll, adjustments, policy, and source data affecting that period, including retroactive leave/status changes. Correct later errors with an adjustment in a later period; its description names the original period and reason. Never overwrite finalized history.

Drivers can view/print finalized payroll only; ADMIN may view clearly labelled drafts. Annual totals are grouped from finalized monthly periods; a month with no payroll displays “No payroll”, not zero income. [Source: report, §3.7.3.]

## Reports

- **Monthly driver status:** Separate end-of-month snapshot from changes during the month. For a closed month, use the state immediately before 00:00 on the next month’s first day. For the current month, use now and label it provisional through the stated date; do not use future scheduled states as actual. Include all drivers whose start date is no later than the report cutoff, including resigned drivers. The six employment statuses partition the total; active workforce is total drivers minus RESIGNED. Locked-account count is separate and may overlap any employment status. Report new hires by `start_date` in the month; distinguish resigned at month end from resignations starting during that month. Historical reports do not exclude currently archived profiles. [Source: report, §3.8.1.]
- **Workforce composition:** Age uses completed years at the report date. Group education by code; count distinct drivers by license class (one driver may appear in multiple classes). Vehicle group uses assignment effective at cutoff and includes “unassigned”. Area uses current area. Tenure runs from start date to report cutoff or earlier resignation date. Workdays/hours come from closed activity sessions; trip counts from COMPLETED bookings by `completed_at` month; income from FINALIZED payroll, averaged over drivers with a payroll row. For active drivers use tenure bands `<1 year`, `1–<3 years`, and `≥3 years`. Current education, area, and contact fields do not reconstruct historical values. Aggregate one-to-many license/assignment data separately to avoid multiplying income. [Source: report, §3.8.2.]
- **Payroll PDF:** Monthly output includes company name, period, driver code/name snapshot, workdays, hours, completed bookings, trip rate, base, adjustment details, net, and finalization time. Annual output has 12 month rows, payroll availability, and total of finalized months. Generate from finalized data; binary PDFs need not be stored in the database. [Source: report, §3.8.3.]

### Finance and top drivers

Revenue is the sum of `fare_amount` for COMPLETED bookings in the local month of `completed_at` in `Asia/Ho_Chi_Minh`. Expense is the sum of `net_amount` from FINALIZED payroll by payroll period month plus stock receipt `total_amount` by `received_on`; profit is revenue minus expense. Reports group by month, calendar quarter, or year. Annual grouping includes years with data up to the requested year. [Source: owner decision 2026-12-15; dmp-api PR #38.]

For each calendar quarter, rank up to ten drivers with COMPLETED bookings by trip count descending, then closed-session work hours descending, then `driver_code` ascending. Booking quarters use local `completed_at`; session quarters use `work_date`. The default year is the current year in `Asia/Ho_Chi_Minh`. [Source: owner decision 2026-12-15; dmp-api PR #38.]

## Advanced booking search

Search accepts a tree of AND, OR, and NOT nodes and conditions using `eq`, `ne`, `gt`, `gte`, `lt`, and `lte` (`==`, `!=`, `>`, `>=`, `<`, `<=`). These comparisons apply to `fare_amount`, `requested_at`, `completed_at`, `driver_id`, and `customer_id`; `status` supports only `eq` and `ne`, while `pickup_address` and `dropoff_address` support `eq`, `ne`, and `contains`. Datetimes must include a timezone. The tree has a maximum depth of five and at most 20 conditions; invalid fields, operators, values, or trees return 422. [Source: owner decision 2026-12-15; dmp-api PR #38.]

## Owner decisions

Q1–Q10 record owner-approved decisions from 2026-10-27; Q5 was superseded on 2026-12-17.

- **OWNER-APPROVED: Q1 (2026-10-27):** DRIVER may move their own booking to IN_PROGRESS or COMPLETED; ADMIN may transition any booking.
- **OWNER-APPROVED: Q2 (2026-10-27):** Cancellation is allowed from PENDING or ASSIGNED only.
- **OWNER-APPROVED: Q3 (2026-10-27):** Drivers start/end sessions in the app; client generates `source_key` as a UUID idempotency key.
- **OWNER-APPROVED: Q4 (2026-10-27):** ADMIN applies SUSPEND directly with `source_request_id = NULL`; keep SUSPEND request type for compatibility.
- **OWNER-APPROVED: Q5 (2026-10-27; superseded 2026-12-17):** Enter `fare_amount` on completion; add a separate column if forecast fare is later required.
- **OWNER-APPROVED: Q6 (2026-10-27):** At effective resignation, reject login and refresh when RESIGNED is effective, and run a daily job to close `driver_vehicles` assignments.
- **OWNER-APPROVED: Q7 (2026-10-27):** For now, state the original period in adjustment `description`; add a source-period column if trace reporting is later needed.
- **OWNER-APPROVED: Q8 (2026-10-27):** Customer phone stays unique across the full table, including archived customers.
- **OWNER-APPROVED: Q9 (2026-10-27):** Redraw the BFD with three top-level branches: Management, Driver, Customer.
- **OWNER-APPROVED: Q10 (2026-10-27):** Use CHECK values for `education_level` as listed in the report; keep `license_class` free-form.

- **Owner decision (2026-12-17; supersedes Q5):** Every booking has a fare at creation. Until a fare table exists, the server generates a random fare from 30,000 to 500,000 VND inclusive, in multiples of 1,000 VND; the client does not supply it. The fare remains fixed through status transitions and is not entered at completion. Revenue continues to include only COMPLETED bookings in the local month of `completed_at`.

- **Owner decisions (2026-12-15):** Use Orca delivery with Codex implementation and OpenCode review and merge; omit the truncated “Gói deal” item. Vehicle supplies are the stocked entity; receipts add stock and issues to a vehicle subtract it. [Source: owner decision 2026-12-15; dmp-api PR #38.]
- **Owner decisions (2026-12-15):** Revenue, expenses, and driver ranking follow the definitions above. Excel import is placed in stock receipts, and PDF remains in payroll. Recorded stock documents are not edited or deleted; correction requires a new adjustment document. [Source: owner decision 2026-12-15; dmp-api PR #38.]

**No item in feedback §5 remains NEEDS-OWNER.** [Source: owner decision 2026-10-27; feedback §5.]
