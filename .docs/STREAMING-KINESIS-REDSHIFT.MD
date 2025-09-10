# 📘 Streaming Data Pipeline with Kinesis and Redshift – CloudFormation Template

This repository contains the IaC for a **real-time data ingestion pipeline** using **Kinesis Data Streams** and **Amazon Redshift** for near real-time analytics.

---

## 📋 Overview
This architecture provisions:
1. **Kinesis Data Stream** for ingesting high-velocity data.  
2. **Kinesis Firehose** to buffer and batch records.  
3. **Redshift Cluster** as the analytics warehouse.  
4. **CloudWatch Alarms** to monitor stream health.  

Best for **real-time dashboards**, telemetry, and log analytics.

---

## 🛠️ Architecture & Resources

- **Amazon Kinesis Data Stream**: Ingest events.  
- **Amazon Kinesis Firehose**: Deliver data to Redshift.  
- **Amazon Redshift Cluster**: Stores processed batches.  
- **CloudWatch Alarms**: Stream monitoring.  
- **IAM Role**: Grants Firehose access to Redshift.  

---

## ✅ To-Do
- [ ] **AWS::Kinesis::Stream**  
- [ ] **AWS::KinesisFirehose::DeliveryStream**  
- [ ] **AWS::Redshift::Cluster**  
- [ ] **AWS::CloudWatch::Alarm**  
- [ ] **AWS::IAM::Role**  

---

## 🗂️ File Structure
