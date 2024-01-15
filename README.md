# AWS Cost Anomaly Detector

Automated tool to detect unusual spending patterns in AWS accounts and send real-time alerts to prevent budget overruns.

## Overview

This tool monitors AWS Cost Explorer data daily, identifies anomalies using statistical analysis, and sends notifications via Slack/Email when unusual spending is detected. Perfect for FinOps teams managing multiple AWS accounts.

## Features

- **Daily Cost Monitoring**: Automatically fetches cost data from AWS Cost Explorer
- **Anomaly Detection**: Uses moving averages and standard deviation to identify unusual spending
- **Multi-Account Support**: Monitor costs across multiple AWS accounts
- **Service-Level Analysis**: Detect anomalies at the service level (EC2, S3, RDS, etc.)
- **Slack Integration**: Send alerts to Slack channels with cost details
- **Email Notifications**: Send detailed reports via email
- **Historical Tracking**: Store anomaly history for trend analysis
- **Configurable Thresholds**: Customize sensitivity for different environments

## How It Works

```
┌─────────────────┐
│  AWS Cost       │
│  Explorer API   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Fetch Daily    │
│  Cost Data      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Baseline &     │
│  Detect Anomaly │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Alert     │
│  (Slack/Email)  │
└─────────────────┘
```

## Installation

```bash
git clone https://github.com/Santosh-Alete/cost-anomaly-detector.git
cd cost-anomaly-detector
pip install -r requirements.txt
```

## Configuration

Create `config.yaml`:

```yaml
aws:
  accounts:
    - account_id: "123456789012"
      name: "Production"
    - account_id: "987654321098"
      name: "Development"
  
  regions:
    - us-east-1
    - us-west-2

detection:
  lookback_days: 30
  threshold_std_dev: 2.5  # Alert if cost exceeds 2.5 standard deviations
  minimum_cost_change: 100  # Only alert if change is > $100

notifications:
  slack:
    enabled: true
    webhook_url: "https://hooks.slack.com/services/YOUR/WEBHOOK/URL"
    channel: "#finops-alerts"
  
  email:
    enabled: true
    smtp_host: "smtp.gmail.com"
    smtp_port: 587
    from_email: "alerts@company.com"
    to_emails:
      - "finops-team@company.com"
```

## Usage

### Run Once

```bash
python anomaly_detector.py --config config.yaml
```

### Schedule Daily (Cron)

```bash
# Run every day at 9 AM
0 9 * * * /usr/bin/python3 /path/to/anomaly_detector.py --config /path/to/config.yaml
```

### Docker

```bash
docker build -t cost-anomaly-detector .
docker run -v $(pwd)/config.yaml:/app/config.yaml cost-anomaly-detector
```

## Example Output

```
🔍 AWS Cost Anomaly Detection Report
Generated: 2024-02-15 09:00:00

Account: Production (123456789012)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

⚠️  ANOMALY DETECTED: EC2
   Current Cost: $8,450
   Expected Cost: $5,200 (±$800)
   Deviation: +62.5% (+3.2σ)
   Change: +$3,250

⚠️  ANOMALY DETECTED: RDS
   Current Cost: $2,100
   Expected Cost: $1,200 (±$150)
   Deviation: +75% (+6.0σ)
   Change: +$900

✅ Normal: S3 ($450, expected $420)
✅ Normal: Lambda ($120, expected $115)

Total Anomalies: 2
Total Unexpected Cost: $4,150
```

## Slack Alert Example

![Slack Alert](docs/slack-alert-example.png)

## Detection Algorithm

1. **Fetch Historical Data**: Get last 30 days of cost data
2. **Calculate Baseline**: Compute moving average and standard deviation
3. **Compare Current Cost**: Check if today's cost exceeds threshold
4. **Filter Noise**: Ignore changes below minimum threshold ($100)
5. **Send Alert**: Notify if anomaly detected

## AWS Permissions Required

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ce:GetCostAndUsage",
        "ce:GetCostForecast",
        "organizations:ListAccounts"
      ],
      "Resource": "*"
    }
  ]
}
```

## Real-World Impact

At my previous organization:
- Detected $12K EC2 cost spike within 2 hours (misconfigured autoscaling)
- Identified $5K/day RDS overprovisioning
- Caught forgotten test environments costing $800/month
- Reduced mean time to detect cost issues from 7 days to < 1 day

## Contributing

Pull requests welcome! Please open an issue first to discuss changes.

## License

MIT License

## Author

Santosh Alete  
Cloud FinOps Engineer  
[LinkedIn](https://www.linkedin.com/in/santosh-r-alete-09260a27b/) | [GitHub](https://github.com/Santosh-Alete)
