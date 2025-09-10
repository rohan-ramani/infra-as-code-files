# 📘 Data Archival and Tiered Storage with S3 and Glacier – CloudFormation Template

This repo provisions an **archival system** with lifecycle rules and tiered storage.

---

## 📋 Overview
The template provisions:
1. **S3 bucket** for primary data storage.  
2. **Lifecycle policies** to move old data to Glacier.  
3. **Glacier Vault** for long-term retention.  
4. **CloudWatch metrics** for storage monitoring.  

---

## 🛠️ Architecture & Resources

- **Amazon S3 Bucket**: Active data.  
- **Lifecycle Rules**: Transition to Glacier.  
- **Amazon Glacier Vault**: Archive.  
- **IAM Role**: For access management.  

---

## ✅ To-Do
- [ ] **AWS::S3::Bucket** (with lifecycle rules).  
- [ ] **AWS::Glacier::Vault**.  
- [ ] **AWS::CloudWatch::Alarm** (optional).  
- [ ] **AWS::IAM::Role**.  

---

## 🗂️ File Structure