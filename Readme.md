# AWS Lambda – Automated Snapshot Cleanup  

This project demonstrates how to use **AWS Lambda** with **Python (boto3)** to automatically clean up **unused EC2 snapshots**, reducing manual effort and optimizing AWS storage costs.  

---

## 🚀 Project Aim  
- Delete snapshots that are **not associated with any volume**.  
- Delete snapshots that are **associated with a volume but the volume is not attached to any EC2 instance**.  

---

## 🛠 Tech Stack  
- **AWS Lambda** (Serverless Compute)  
- **Python 3.x** with **boto3**  
- **Amazon EC2** (Snapshots, Volumes, Instances)  
- **AWS IAM** (Role-based permissions)  
- **Amazon CloudWatch** (Event trigger)  

---

## Fork this repo for later use

---
## ⚙️ Setup Instructions  

### 1. Create Lambda Function  
- Log in to **AWS Console → Lambda → Create function**  
- Choose **Python 3.x** as runtime  

### 2. Configure IAM Role  
- Create a new IAM policy with these permissions:  
  - `DescribeInstances`  
  - `DescribeVolumes`  
  - `DescribeSnapshots`  
  - `DeleteSnapshot`  
- Attach this policy to the Lambda’s execution role  

### 3. Update General Settings  
- Set **Timeout = 10 seconds** (to avoid unnecessary AWS charges)  

### 4. Add Code  
- Copy code from `lambda_function.py` in this repo  
- Paste into Lambda code editor → Save → Deploy  

### 5. Test the Function  
- Create an **EC2 instance** and take a **snapshot of its volume**  
- Run the Lambda test → Snapshot will remain (since it’s linked to active volume)
  
<img width="1069" height="286" alt="Screenshot 2025-09-05 193042" src="https://github.com/user-attachments/assets/359bc032-b430-4517-b645-30837e366aef" />

- Delete the **EC2 instance** and run Lambda again → Snapshot will be deleted automatically
  
  <img width="1103" height="814" alt="Screenshot 2025-09-05 191807" src="https://github.com/user-attachments/assets/e923b185-71e0-43fa-bc12-a441cc5c7509" />


---

## ✅ Expected Output  

- **Before deletion:** Snapshots exist but are linked to volumes/instances
  
<img width="1153" height="348" alt="Screenshot 2025-09-05 192747" src="https://github.com/user-attachments/assets/6819867c-35ab-409e-9b39-eb0d4ad28355" />
  
- **After deletion:** Unused snapshots are automatically removed
  
<img width="1527" height="733" alt="Screenshot 2025-09-05 193145" src="https://github.com/user-attachments/assets/cda9432b-b63e-4745-8a7b-6a62b35de8b1" />

---

## 📊 Key Learning  

- Hands-on with **serverless computing**  
- Configuring **event-driven automation** with CloudWatch  
- Securing automation with **IAM role-based access**  
- **Cost optimization** by cleaning unused resources  

---
