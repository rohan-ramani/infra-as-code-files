# 📘 ETL Pipeline – CloudFormation Template

This repository will contain the infrastructure-as-code (IaC) setup for deploying a simple **ETL pipeline** using **AWS CloudFormation**.

---

## 📋 Overview

This ETL process is designed to:
1. **Extract** data from an S3 bucket (e.g., CSV or JSON files uploaded by users or systems).
2. **Transform** the data using an AWS Lambda function (e.g., parse, clean, enrich).
3. **Load** the transformed data into a target S3 bucket or a DynamoDB table.

The process is **event-driven**, triggered automatically when new data lands in the source S3 bucket.

---

## 🛠️ Architecture & Resources

This ETL pipeline will use the following AWS resources:

### 1. **S3 Buckets**
- **Source Bucket**: Stores raw input files (e.g., `etl-source-bucket`).
- **Destination Bucket** *(optional)*: Stores transformed output files (e.g., `etl-output-bucket`).

### 2. **Lambda Function**
- Handles the transformation logic.
- Triggered by S3 `ObjectCreated` events.
- Can optionally write to another S3 bucket or push data to DynamoDB.

### 3. **IAM Role & Policies**
- A role assumed by the Lambda function.
- Grants permissions to:
  - Read from the source S3 bucket.
  - Write to the destination S3 bucket or DynamoDB.
  - Log to Amazon CloudWatch.

### 4. **CloudWatch Logs**
- Captures logs from Lambda for debugging and monitoring.

---

## 🧪 ETL Process Description

1. **Extract**  
   A new file (e.g., `data.csv`) is uploaded to the **source S3 bucket** by an external system or user.

2. **Transform**  
   A **Lambda function** is automatically triggered. It:
   - Reads the uploaded file.
   - Parses and processes each record (e.g., format standardization, filtering).
   - Optionally enriches the data.

3. **Load**  
   The processed data is:
   - Written to a **destination S3 bucket**, **OR**
   - Loaded into a **DynamoDB table** for query and downstream use.

---

## ✅ To-Do: Define CloudFormation Template

The following resources will need to be defined in the CloudFormation file (`etl-pipeline.yaml`):

- [ ] **AWS::S3::Bucket**
  - Source Bucket
  - (Optional) Destination Bucket

- [ ] **AWS::Lambda::Function**
  - Python or Node.js runtime
  - Attached to S3 event trigger

- [ ] **AWS::IAM::Role**
  - Lambda execution role with necessary permissions

- [ ] **AWS::S3::BucketNotificationConfiguration**
  - To trigger the Lambda on file upload

- [ ] **AWS::DynamoDB::Table** *(optional, if writing to a DB)*

- [ ] **AWS::Logs::LogGroup** *(optional, for custom retention settings)*

---

## 🗂️ File Structure (Planned)


