# Qualifying an AWS architecture

Before discussing services, ask the business owner what would happen if the current system stayed in place for another year. The answer sets a useful limit on the time and money worth spending on alternatives.

## Define the decision

Agree on a measurable outcome, a deadline and who will decide. Separate fixed requirements from preferences. For a tender, ask which terms are mandatory and seek written clarification where a different interpretation would change the bid.

For example, “recover within two hours” could mean restarting a database or restoring the full business process. Ask whether the clock includes detection, data checks and reconnecting dependent applications. The answer can change the recovery design and its cost.

## Compare feasible options

Keep the current system as a baseline. Compare a targeted improvement with moving part or all of the workload to AWS. Use the same demand, service levels and [cost period](cost-and-assumptions.md) for each option.

- **Workload fit.** Check peak demand, idle periods, response times and tolerance for interruption. Average use can hide a short peak that determines capacity.
- **Dependencies.** Trace one transaction from start to finish. Which calls still cross a network boundary? Check latency, data volume, vendor support, licensing and available capacity in the proposed Region.
- **Failure.** If a link or dependency fails, can work wait, restart or fall back safely? Ask for a recovery test or identify what a trial must prove.

## Check security and ownership early

Trace sensitive data through processing, logs, backups and support access. Ask the data owner which locations and access paths are permitted, and what policy or contract supports that answer. A restriction on backup location alone can rule out a recovery option.

Check whether the proposed account structure, workforce access and key ownership fit existing controls. Under the [AWS shared responsibility model](https://aws.amazon.com/compliance/shared-responsibility-model/), customer duties vary by service. Identify who will monitor failures, respond to incidents and test recovery. Include any skills or support gaps in the comparison.

Use the [readiness checklist](https://github.com/aleksandarnenov/aws-security-checklist) when a control needs closer review.

## Recommend the next step

- **Proceed to validation** when the benefit is clear and a limited test can resolve the main uncertainty. Define the pass condition first.
- **Pause** when evidence is missing. Name the person who can supply it and explain which option it affects.
- **Stop or reconsider** an option when it conflicts with a binding requirement or a simpler change meets the same need at lower risk.

A recommendation to investigate an option leaves detailed architecture validation and approval open.

[See the 90-minute example](architecture-decision-example.md) · [Portfolio](README.md)
