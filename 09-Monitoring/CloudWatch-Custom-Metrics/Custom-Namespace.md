# Custom namespaces and instance names

A namespace groups metrics. A custom namespace appears after the first successful publish; there is no separate namespace creation command. Avoid the `AWS/` prefix for custom namespaces. Names and dimension values are case-sensitive.

| Example | What it is |
| --- | --- |
| `AWS/EC2` | AWS-managed EC2 metrics such as `CPUUtilization` |
| `CWAgent` | The CloudWatch Agent's default namespace for classic metrics |
| `TechnicalTantra/EC2` | The main custom namespace in this lab |
| `CustomEC2` | A second custom namespace used for a quick test |

A classic CloudWatch metric is identified by its namespace, metric name, and **complete dimension set**, scoped to an AWS account and Region. These are distinct series:

| Namespace | Metric | Dimensions |
| --- | --- | --- |
| `TechnicalTantra/EC2` | `CustomCPUUtilization` | `InstanceId=i-0123456789abcdef0` |
| `TechnicalTantra/EC2` | `CustomCPUUtilization` | `InstanceId=i-0123456789abcdef0`, `InstanceName=LAB-WEB-01` |
| `CustomEC2` | `TestCPU` | None |

## Which instance name should I use?

- **In the EC2 console:** The `Name` tag is a display label. Renaming it does not change the actual `InstanceId` or rewrite any CloudWatch datapoints.
- **In a custom metric:** Publish `InstanceName=LAB-WEB-01` as an explicit dimension if you need it for filtering. Keep the real ID in `InstanceId` when monitoring a real instance. CloudWatch does not automatically copy the EC2 `Name` tag into your CLI-published metrics.
- **In a dashboard:** If you only need a readable legend, set a custom label on the graph instead of publishing a second series. When a published dimension value changes, CloudWatch starts another series; it does not rename the original one.

**Exam takeaway:** Custom metrics don't replace or rename `AWS/EC2` metrics. For example, use built-in `CPUUtilization` for EC2 CPU and the CloudWatch Agent for guest memory and filesystem utilization.

References: [CloudWatch metrics concepts](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch_concepts.html) · [EC2 tags](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Using_Tags.html)
