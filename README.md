# AWS CLI S3 Security, Versioning Recovery & CloudWatch Incident Alerting

## Architecture Diagram
![S3 CLI & CloudWatch Incident Architecture](0-s3-cloudwatch-architecture.jpg)

## Overview
Cloud Support operations require managing storage securely from the Linux command line and responding proactively to infrastructure incidents before users are impacted. This project implements two core operational workflows in `us-west-2` (Oregon):
1. **Storage Security & Data Recovery (AWS CLI v2 / Ubuntu WSL):** Provisioned a locked-down **Amazon S3** backup bucket, simulated an accidental configuration overwrite and deletion, and restored the clean production object version via the CLI.
2. **Proactive Incident Monitoring (CloudWatch & SNS):** Configured 1-minute detailed EC2 monitoring, automated threshold alarms (`CPUUtilization > 70%`), and real-time email alerting via **Amazon SNS**.

---

## Part 1: S3 Security Hardening & CLI Version Recovery
* **Public Access Lockdown:** Enforced all four S3 `PublicAccessBlock` controls (`BlockPublicAcls`, `IgnorePublicAcls`, `BlockPublicPolicy`, `RestrictPublicBuckets`) via `aws s3api` to prevent accidental public exposure, using 5-minute **Presigned URLs** (`aws s3 presign`) for temporary authorized sharing.
* **Accidental Overwrite & Deletion Recovery:** Enabled S3 Versioning (`Status=Enabled`), simulated a broken configuration overwrite (`v2`) followed by object deletion (`aws s3 rm`), inspected object history using `list-object-versions`, and removed both the `DeleteMarker` and faulty `v2` `VersionId` to restore the original `v1` production file:

![WSL S3 CLI Recovery Proof](1-wsl-s3-cli-recovery.png)

---

## Part 2: CloudWatch CPU Alarm & Automated SNS Incident Alerts
* **Detailed Metric Collection:** Deployed an Amazon Linux 2023 EC2 instance (`monitored-app-server`) with 1-minute Detailed CloudWatch Monitoring enabled and troubleshooted VPC route table (`igw`) and Security Group inbound rules for administrative SSH access.
* **Threshold Evaluation & Alerting:** Configured CloudWatch Alarm `High-CPU-Incident-Server-01` (`CPUUtilization > 70%` for 1 datapoint within 60 seconds) linked to an Amazon SNS topic (`cloud-ops-incident-alerts`).
* **Live Incident Simulation:** Executed a controlled CPU load test (`stress-ng --cpu 2`) over SSH, verifying automatic transition from `OK` to `In alarm` (`85.01%` CPU) and instant SNS incident email delivery:

![CloudWatch CPU In Alarm Graph](2-cloudwatch-cpu-in-alarm.png)
![SNS Automated Email Alert](3-sns-email-alert.png)
