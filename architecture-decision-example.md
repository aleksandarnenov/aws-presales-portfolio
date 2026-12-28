# Can a retailer process its images in 90 minutes?

This is a synthetic educational example. All timings, volumes and costs are invented. The design has not been tested.

A retailer receives 3,600 product images each night. It has 90 minutes to resize them, check the output and publish the catalogue before a promotion starts. Late images leave products off the site. The retailer can expand its local system for a month or try AWS.

**Recommendation.** Test two more local workers first. Keep AWS as an alternative if local capacity is unavailable or demand grows. The retailer needs a reliable finish time, and the original files are already on site.

## How much time is available?

Assume each image takes 10 seconds on one worker. The images are independent. That gives 36,000 seconds of work, or 10 worker-hours. The estimates below assume an even split and no retries.

- **Keep six local workers.** Processing alone takes 100 minutes. Even before final checks, this misses the deadline.
- **Expand to eight local workers.** Processing takes 75 minutes. Allow five minutes for checks and publication. That leaves ten minutes for delays.
- **Use twelve workers on AWS.** Processing takes 50 minutes. Allow 20 minutes in total for transfers, queueing, startup, checks and publication. That leaves 20 minutes if the workers start together and match local performance.

One option would stage images in Amazon S3 and use [AWS Batch array jobs](https://docs.aws.amazon.com/batch/latest/userguide/array_jobs.html) to process groups of files. The catalogue would stay on site. The publishing team would compare the returned files with the input list and hold incomplete releases. This protects the catalogue from partial updates but makes transfer time part of the deadline.

## What could reverse the cost comparison?

Assume 30 identical nights. Existing local costs continue under both options. Two extra local workers cost a flat USD 600 per month. For AWS, assume USD 180 per month for storage, transfer and monitoring, plus USD 1 per worker-hour. These fictional rates illustrate the comparison. For actual charges, see [AWS Batch pricing](https://aws.amazon.com/batch/pricing/).

- At 10 seconds per image, 300 worker-hours cost USD 300. The AWS total is **USD 480**, leaving a USD 120 monthly advantage before setup and support.
- At 14 seconds on AWS, 420 worker-hours bring the total to **USD 600**. Processing takes 70 minutes each night. With the other 20 minutes, there is no time left for a retry.
- At 15 seconds on AWS, the total reaches **USD 630** and the run takes **95 minutes**. Both comparisons now favor local expansion.

The model assumes only productive worker time is billed. Idle capacity, retries, integration work and extra support could erase the initial saving. For a single month, even USD 120 of additional setup cost would do so.

## What evidence would change the recommendation?

First check that two local workers are available and the software license covers them. Replay a peak night with a retry. At 10 seconds per image, eight workers can process at most 4,080 images in the 85 minutes before final checks. Above that volume, even a perfect run misses the deadline.

Before any cloud trial, ask the data owner whether unreleased images may leave the site, where copies can be held and when they must be removed. Confirm who can read the files, who can publish results and who responds overnight. If policy prohibits external processing, drop this AWS option.

If AWS remains an option, test with generated images of representative sizes and formats. Measure the full run with a retry. Check output quality and billed usage. Favor AWS if local capacity falls short, the trial meets the deadline and the value of publishing on time covers the extra work.

[Cost assumptions](cost-and-assumptions.md) · [Architecture qualification](architecture-qualification.md) · [Portfolio](README.md)
