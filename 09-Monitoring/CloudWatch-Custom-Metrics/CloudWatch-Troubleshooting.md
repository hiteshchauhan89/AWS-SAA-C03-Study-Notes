# CloudWatch custom metrics troubleshooting

Start by separating **discovery** (finding a metric) from **retrieval** (finding a datapoint).

| Symptom | Check |
| --- | --- |
| Namespace or metric not listed after publishing | Check the account with `aws sts get-caller-identity`, the explicit `--region`, and the exact spelling. Allow up to 15 minutes for discovery. |
| Publish returns no output | This is normal on success. Run `echo $?` immediately after the publish command; `0` means the CLI returned successfully, not that discovery has refreshed. If needed, the optional dimensionless `CustomEC2/TestCPU` sample isolates publishing from instance-dimension matching. |
| Metric absent under `AWS/EC2` | Open `TechnicalTantra/EC2` or `CustomEC2` in **All metrics**. Custom publishing does not change the built-in EC2 namespace. |
| `AccessDenied` | Verify the active role, the permissions appropriate to the failing CLI command, and any applicable namespace conditions or organization restrictions. Avoid granting broad admin access for this lab. |
| `list-metrics` finds a metric but the graph is blank | Check the time range, the unit filter, the period, and the **full** published dimension set. For older data use a period supported by retention. |
| Filtering by ID finds multiple metrics | `list-metrics` can match a subset of dimensions. Inspect each returned `Dimensions` array. For `get-metric-statistics` specify the exact original set. |
| Expected server name is missing | Check whether the producer actually included `InstanceName` and whether you're inspecting that series. The EC2 `Name` tag won't backfill it. |
| Metric shows once and doesn't update | The lab sends one sample per command. For real telemetry, check that the intended collector is running and publishing to the right account and Region. |
| No datapoints available right away | Use `get-metric-statistics` for a recent window, then retry after ingestion. Don't repeatedly publish just to make discovery refresh. |
| Previously visible metric disappeared | If no data was published for two weeks, discovery omits it. Query the original time range and exact series while the data is still retained. |
| Agent not publishing | On an authorized host, verify agent service status, effective configuration and IAM role, then check agent logs for validation, permission, or connectivity errors. Do not restart a shared agent just to test this lab. |

```bash
aws configure list
aws sts get-caller-identity
```

For the explicit Region, namespace and dimension queries, see [Publish and verify custom metrics](Custom-Metrics-Setup.md). Avoid sharing unredacted identity output or real infrastructure details in GitHub issues.

References: [AWS CLI list-metrics](https://docs.aws.amazon.com/cli/latest/reference/cloudwatch/list-metrics.html) · [IAM namespace conditions](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/iam-cw-condition-keys-namespace.html)
