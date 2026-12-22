# Pricing and cleanup

For **classic CloudWatch custom metrics**, AWS meters metrics by the hour and charges for hours when data is published to the series, subject to applicable allowances. Check the [CloudWatch pricing page](https://aws.amazon.com/cloudwatch/pricing/) for your Region, applicable pricing tier, and current API allowances. This lab does not assume it is free.

| Scenario | What can be billed? |
| --- | --- |
| An unused custom namespace | No separate namespace fee. |
| Previously published metrics remain visible | Visibility or metric retention alone does not create an ongoing publishing charge. |
| A single sample | Applicable metric usage for that publishing hour, plus applicable API usage; no recurring metric charge just for that sample. |
| A script or agent keeps publishing | Metric usage in each active publishing hour. Additional dimension combinations can increase the number of metered series. Any log collection is priced separately. |
| An alarm or custom dashboard remains | Separate charges may still apply. Stopping publication does not remove either resource. |
| CLI verification or dashboard/API queries | API charges depend on the operation and allowances; do not assume all reads are free. |

For example, the baseline, the instance-name variant, and `TestCPU` are **three** distinct series if you run all the publish steps. Using a dashboard label instead of the optional instance-name variant avoids that extra series.

## If you only ran the one-time CloudShell commands

No metric or namespace deletion is needed or possible. CloudShell does not keep publishing after a one-off command completes. If you did not set up separate alarms, dashboards, or publishers, there is nothing else from this lab to stop.

## If you configured ongoing monitoring

1. Identify the publisher. Disable the lab-only cron job, EventBridge schedule, Lambda publisher, CloudWatch Logs metric filter, or script, if you created one. If a shared CloudWatch Agent sends the data, remove only the lab metric configuration through the normal change process; leave production metrics and logs intact.
2. Review dependencies before removing any lab-only alarms or dashboard resources. Do not delete shared alarms, dashboards, or log groups.
3. Verify no new datapoints arrive after the expected publishing interval. Check Billing or Cost Explorer for CloudWatch usage after billing data refreshes.

## Discovery is not retention

An inactive metric drops out of **All metrics** and `list-metrics` after about two weeks without new data. You can still retrieve retained data using the exact series and time range, until it expires. Standard one-minute points are available for 15 days, then rolled up to five-minute granularity through 63 days and hourly granularity thereafter, up to 455 days (about 15 months).

References: [CloudWatch pricing](https://aws.amazon.com/cloudwatch/pricing/) · [CloudWatch billing and optimization](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch_billing.html) · [Metric retention and expiry](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch_concepts.html)
