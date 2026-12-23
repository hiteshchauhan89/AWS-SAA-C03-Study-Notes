# Publish and verify custom metrics

Run the blocks in order in the same Bash session. No loop or background publisher is started.

## 1. Set the account context and publish one baseline sample

```bash
REGION=ap-south-1
NAMESPACE=TechnicalTantra/EC2
METRIC=CustomCPUUtilization
INSTANCE_ID=i-0123456789abcdef0
INSTANCE_NAME=LAB-WEB-01

aws sts get-caller-identity

aws cloudwatch put-metric-data \
  --region "$REGION" \
  --namespace "$NAMESPACE" \
  --metric-name "$METRIC" \
  --dimensions "InstanceId=$INSTANCE_ID" \
  --value 45 --unit Percent
```

A successful `put-metric-data` normally prints nothing. It publishes a sample; it does not measure EC2 CPU.

## 2. Optionally publish a readable label and a second namespace

Each optional example creates a separate series. Skip these calls if you only want to validate the baseline.

```bash
aws cloudwatch put-metric-data \
  --region "$REGION" --namespace "$NAMESPACE" \
  --metric-name "$METRIC" \
  --dimensions "InstanceId=$INSTANCE_ID,InstanceName=$INSTANCE_NAME" \
  --value 45 --unit Percent

aws cloudwatch put-metric-data \
  --region "$REGION" --namespace "CustomEC2" \
  --metric-name "TestCPU" \
  --value 50 --unit Percent
```

If a real EC2 instance already exists, you can look up its `Name` tag before selecting `INSTANCE_NAME`:

```bash
# Replace the placeholder. Skip this block if you don't have a real lab instance.
REAL_INSTANCE_ID=i-0123456789abcdef0
aws ec2 describe-instances \
  --region "$REGION" --instance-ids "$REAL_INSTANCE_ID" \
  --query "Reservations[].Instances[].Tags[?Key=='Name'].Value | []" \
  --output text
```

This only reads the tag. It does not modify EC2 or update an existing CloudWatch series.

## 3. Discover published metrics

```bash
aws cloudwatch list-metrics --region "$REGION" --metric-name "$METRIC"
aws cloudwatch list-metrics --region "$REGION" --namespace "$NAMESPACE"
aws cloudwatch list-metrics --region "$REGION" --namespace "CustomEC2"

# Optional: locate the series with the readable name.
aws cloudwatch list-metrics --region "$REGION" \
  --namespace "$NAMESPACE" --metric-name "$METRIC" \
  --dimensions "Name=InstanceName,Value=$INSTANCE_NAME"
```

New metrics can take up to 15 minutes to appear in discovery. In the console, select the same Region and go to **CloudWatch → Metrics → All metrics**, then choose the namespace and relevant dimensions.

## 4. Validate the datapoint, not just discovery

The example time window uses GNU `date` (available in CloudShell). Use a window that includes the publish time. This query targets the **baseline** series.

```bash
START_TIME=$(date -u -d '1 hour ago' '+%Y-%m-%dT%H:%M:%SZ')
END_TIME=$(date -u '+%Y-%m-%dT%H:%M:%SZ')

aws cloudwatch get-metric-statistics \
  --region "$REGION" --namespace "$NAMESPACE" --metric-name "$METRIC" \
  --dimensions "Name=InstanceId,Value=$INSTANCE_ID" \
  --start-time "$START_TIME" --end-time "$END_TIME" \
  --period 60 --statistics Average --unit Percent
```

Expect a datapoint with `Average: 45.0` and `Unit: Percent` after ingestion. To query the labeled series instead, add `"Name=InstanceName,Value=$INSTANCE_NAME"` as a second argument after `--dimensions`. To query `TestCPU`, select its namespace and name and omit `--dimensions`. These are one-off samples, so blank intervals are normal.

## 5. Optional: publish a single batch for CPU, memory, disk, network, and EBS

All five samples below go into `TechnicalTantra/EC2` (or your chosen `NAMESPACE`). Run this only if you want five additional custom series. Edit the sample labels and volume ID inside the JSON before publishing if needed. These values are synthetic and do not read EC2 or EBS.

```bash
aws cloudwatch put-metric-data --region "$REGION" --namespace "$NAMESPACE" \
  --metric-data '[
    {"MetricName":"CustomCPUUtilization","Dimensions":[{"Name":"InstanceName","Value":"LAB-WEB-01"}],"Value":45,"Unit":"Percent"},
    {"MetricName":"MemoryUtilization","Dimensions":[{"Name":"InstanceName","Value":"LAB-WEB-01"}],"Value":65,"Unit":"Percent"},
    {"MetricName":"FilesystemUsedPercent","Dimensions":[{"Name":"InstanceName","Value":"LAB-WEB-01"},{"Name":"MountPath","Value":"/"}],"Value":70,"Unit":"Percent"},
    {"MetricName":"NetworkIn","Dimensions":[{"Name":"InstanceName","Value":"LAB-WEB-01"}],"Value":102400,"Unit":"Bytes"},
    {"MetricName":"EBSReadBytes","Dimensions":[{"Name":"InstanceName","Value":"LAB-WEB-01"},{"Name":"VolumeId","Value":"vol-0123456789abcdef0"}],"Value":512000,"Unit":"Bytes"}
  ]'
```

List the namespace again after discovery. CloudWatch groups the metrics by dimension names; the filesystem and volume examples have their own dimension sets. The name-only CPU series is also separate from the ID-based examples above.

## From lab samples to live monitoring

| Signal | Prefer this source |
| --- | --- |
| EC2 CPU, network bytes/packets, instance status checks | `AWS/EC2` |
| EBS volume bytes and operations | `AWS/EBS`, using `VolumeId` |
| Guest memory, filesystem usage/free space, swap | CloudWatch Agent |
| Custom application or business signals | Application instrumentation or `PutMetricData` |

A dashboard can graph multiple namespaces without republishing them. If you do use the CloudWatch Agent, configure its namespace and supported dimensions deliberately; do not assume an arbitrary EC2 tag is fetched automatically. A custom publisher can publish selected service metrics under a shared namespace, but creates extra billable series and operational overhead.

References: [Publish custom metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/publishingMetrics.html) · [CloudWatch Agent configuration](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Agent-Configuration-File-Details.html)
