# 📘 Machine Learning Feature Store with DynamoDB and S3 – CloudFormation Template

This repo provisions the components for a **feature store** used in ML pipelines.

---

## 📋 Overview
The setup provisions:
1. **DynamoDB table** for online feature access (low-latency).  
2. **S3 bucket** for offline batch feature storage.  
3. **Glue Catalog** for offline schema registration.  
4. **IAM roles** for ML pipelines to read/write features.  

---

## 🛠️ Architecture & Resources

- **Amazon DynamoDB**: Online feature store.  
- **Amazon S3**: Batch features.  
- **AWS Glue**: Metadata catalog.  
- **IAM Roles**: Access for training jobs and inference.  

---

## ✅ To-Do
- [ ] **AWS::DynamoDB::Table**  
- [ ] **AWS::S3::Bucket**  
- [ ] **AWS::Glue::Database**  
- [ ] **AWS::IAM::Role**  

---

## 🗂️ File Structure
