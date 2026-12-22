# Amazon CloudWatch Custom Metrics: Hands-on Lab

**Author:** Hitesh Chauhan · **Technical Tantra** · **AWS SAA-C03**

Publish a sample CPU metric, give it a readable server label, and verify that CloudWatch received the datapoint. Then learn which settings and resources can continue to incur charges.

| Step | Guide |
| --- | --- |
| 1 | [Understand namespaces, metric names, and dimensions](Custom-Namespace.md) |
| 2 | [Publish, discover, and validate metrics with AWS CLI](Custom-Metrics-Setup.md) |
| 3 | [Troubleshoot discovery and datapoint issues](CloudWatch-Troubleshooting.md) |
| 4 | [Review charges and clean up](CloudWatch-Pricing-and-Cleanup.md) |

## Before you start

- Use AWS CloudShell (Bash) or AWS CLI v2 in Bash with credentials for a **sandbox account**. Examples use Mumbai (`ap-south-1`); change the Region consistently if needed.
- Your role needs `cloudwatch:PutMetricData`, `cloudwatch:ListMetrics`, and `cloudwatch:GetMetricStatistics` for the core lab. Looking up tags optionally needs `ec2:DescribeInstances`. A namespace-restricted publisher needs access to each example namespace it uses.
- No running EC2 instance or CloudWatch Agent is required. The examples publish **synthetic** values; the example instance ID is a placeholder and doesn't associate the series with an actual EC2 instance.
- This lab makes AWS API calls and may incur charges. It creates no alarms, dashboards, or scheduled publishers. Review [pricing and cleanup](CloudWatch-Pricing-and-Cleanup.md) before running it.

**Success criteria:** Find `CustomCPUUtilization` in `TechnicalTantra/EC2`, distinguish the two dimension sets, and retrieve a datapoint with an average of `45 Percent` from the baseline series.

[Back to Module 09: Monitoring & Management](../README.md)
