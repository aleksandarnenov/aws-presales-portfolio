# Cost drivers and assumptions

Compare options over the same period and against the same business requirement. Rule out any option that misses a hard deadline before comparing prices.

## Establish a fair baseline

Ask finance which costs would actually disappear if the workload moved. A shared server that stays under contract may free up capacity without releasing any cash. Show that benefit separately.

Compare recurring costs over a typical month and a busy month. Then include one-time work over the decision period, such as migration, testing, parallel operation and exit fees. State the currency, Region, pricing date and treatment of tax, support and discounts.

## Find the assumptions that matter

- **Compute.** Use job counts, duration, concurrency and idle time. Check how retries and minimum capacity affect billed usage. More workers may shorten a run without reducing total work.
- **Data.** Map volumes, transfer direction and frequency. Include requests, retention, backup copies, restores and logs. A change in where data is processed can change several costs at once.
- **Licensing.** Check deployment rights, minimum quantities, standby systems and peak concurrency with the vendor. Keep unconfirmed rights visible as a feasibility question.
- **Operations.** Include monitoring, incident cover and the time needed to maintain two environments. Distinguish additional spend from demands on existing staff.

Use measured values where possible. Label forecasts and record the source of each important estimate. If a cost is unknown, show how much room remains for it before the preferred option changes.

## Test the decision

In the [nightly processing example](architecture-decision-example.md), the AWS option has room for USD 420 of variable cost per month. At an assumed USD 1 per worker-hour, an extra four seconds per image uses up the entire advantage. Measuring processing time matters more than refining a minor storage estimate.

Check hourly demand before considering [Compute Savings Plans](https://docs.aws.amazon.com/savingsplans/latest/userguide/what-is-savings-plans.html). An hourly spending commitment can go unused between nightly runs unless other eligible usage absorbs it. Compare that exposure with paying on demand.

Use the [AWS cost optimization guidance](https://docs.aws.amazon.com/wellarchitected/latest/framework/cost-optimization.html) to review the assumptions. Revisit the comparison when demand, licensing or the architecture changes.

[Portfolio](README.md)
