# Automatic Receipt Processor using AWS 🧾

A **serverless AWS solution** that automatically processes receipts:  
Upload your receipt → Extract details → Store in DynamoDB → Get an email notification.  

**User Side:**  
- Upload receipts to **Amazon S3**  
- Receive an **email notification** confirming the receipt has been processed  

**Backstage (AWS Workflow):**  

---

## 🛠️ Tech Stack Used
- **Amazon S3** – Upload receipts  
- **Amazon DynamoDB** – Store processed receipt data  
- **Amazon SES** – Send email notifications  
- **AWS Lambda** – Event-driven processing  
- **Amazon Textract** – Extract receipt details  

---

## ⚡ Step-by-Step Setup

### 1. Create S3 Bucket
1. Go to the **S3 console** in AWS  
2. Create a bucket named: receipts-processor-yourname
3. Create a folder (object) inside the bucket named: incoming/
   
---

### 2. Create DynamoDB Table
1. Go to **DynamoDB console**  
2. Create a table named: Receipts
3. Set **Partition Key** as: receipt_id (String)
4. Optional: Set **Sort Key** as: date (String)  


---

### 3. Configure SES Email
1. Go to **SES console → Configuration → Identities**  
2. Click **Create Identity → Email Address**  
3. Enter the email you want to receive notifications from  
4. Verify the email via the verification email AWS sends  

---

### 4. Set Up IAM Role
1. Go to **IAM console → Roles → Create role**  
2. Select **AWS service → Lambda**  
3. Attach the following permissions:  
- AmazonS3ReadOnlyAccess  
- AmazonTextractFullAccess  
- AmazonDynamoDBFullAccess  
- AmazonSESFullAccess  
- AWSLambdaBasicExecutionRole  
4. Name the role: receiptprocessinglambdarole


---

### 5. Create Lambda Function
1. Go to **Lambda console → Create function**  
2. Name:ReceiptProcessor  
3. Runtime: **Python 3.9**  
4. Permissions: **Use existing role → receiptprocessinglambdarole**  
5. Click **Create Function**  

---

### 6. Configure Lambda Function
1. Go to **Configuration → General Configuration**  
2. Set **Timeout**: 3 sec → 3 min (Textract may take time for complex receipts)  
3. Add **Environment Variables**:  
| Key | Value |
|-----|-------|
| DYNAMODB_TABLE | Receipts |
| SES_SENDER_EMAIL | your-email@example.com |
| SES_RECIPIENT_EMAIL | your-email@example.com |

---

### 7. Add Lambda Code
1. Scroll down to **Code** section in Lambda  
2. Copy & paste `lambda_function.py`  
3. Click **Deploy**  

---

### 8. Configure S3 Event Notification
1. Go to your **S3 bucket → Properties → Event Notifications**  
2. Create a new event notification:  
- Name: `receiptupload`  
- Prefix: `incoming/`  
- Event type: **All object create events**  
- Destination: **Lambda function → ReceiptProcessor**  

---

### 9. Test the Project
1. Upload a sample receipt to **S3** (`incoming/`)  
2. Monitor **CloudWatch metrics** for Lambda function execution  
3. Check **DynamoDB table** for stored receipt data  
4. Check your email for notification (sometimes it goes to spam)  

✅ Done! Your automatic receipt processor is live and working.

---

## 🧠 Key Learnings
- Event-driven AWS architecture  
- AWS Lambda + Textract integration  
- Automating workflows with serverless services  
- Permissions & IAM role configuration  
- Handling notifications via SES  

---

## 📬 Contact
Created by **Khushi Parmar**  
[Parmar Khushi](https://www.linkedin.com/in/khushi-parmar-630a39284/)
