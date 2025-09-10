# 📘 Data Lake Foundation with S3 and Glue – CloudFormation Template

This repository will define the infrastructure for a basic **data lake** using Amazon **S3** as the storage layer and AWS **Glue** for metadata cataloging and query enablement.

---

## 📋 Overview
This setup provisions:
1. **Central S3 buckets** for raw, curated, and analytics-ready data.  
2. **AWS Glue Data Catalog** for schema discovery.  
3. **Glue Crawlers** to automatically infer schemas from new datasets.  
4. **Glue Database** to organize tables for querying.  

This setup is ideal for organizations starting their **data lake journey** and needing a scalable, serverless metadata-driven architecture.

---

## 🛠️ Architecture & Resources

### 1. **Amazon S3**
- **Raw Bucket**: Stores ingested, unprocessed data.  
- **Curated Bucket**: Stores cleaned, transformed data.  
- **Analytics Bucket**: Stores query-ready datasets.  

### 2. **AWS Glue**
- **Glue Catalog** (central metadata store).  
- **Glue Crawlers** configured for raw and curated buckets.  
- **Glue Database** that maps schemas.  

### 3. **IAM Roles**
- Permissions for Glue to access S3 buckets.  
- Optional cross-account access roles.  

---

## ✅ To-Do: Define CloudFormation Template
- [ ] **AWS::S3::Bucket** (raw, curated, analytics)  
- [ ] **AWS::Glue::Database**  
- [ ] **AWS::Glue::Crawler** (for raw and curated buckets)  
- [ ] **AWS::IAM::Role** for Glue execution  

---

## 🗂️ File Structure (Planned)
