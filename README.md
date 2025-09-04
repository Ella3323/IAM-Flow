# 🔐 IAM Flow Project

This project demonstrates how Identity and Access Management (IAM) works using a simple example flow.  
It explains the difference between **authentication** and **authorization**, and shows how IAM policies control access in AWS-like environments.

## 📊 IAM Flow (ASCII Diagram)

Principal (User/App/Service)
|
v
Authentication (Prove Identity: password, MFA, certs)
|
v
Request (Ask to perform an action, e.g., delete S3 file)
|
v
Authorization (Check IAM policies, roles, conditions)
|
+----+----+
| |
v v
Resource Deny Access
(Data/App/API)
|
v
Audit & Logging (CloudTrail, SIEM)


## 📝 Explanation of the Flow

1. **Principal** — the actor making a request (user, app, or service).  
2. **Authentication** — verifying the principal’s identity (password, MFA, certificate).  
3. **Request** — the action they want to perform (e.g., delete an S3 object).  
4. **Authorization** — the system checks IAM policies/roles to see if the action is permitted.  
5. **Resource** — the target resource (e.g., S3 bucket, API, database).  
6. **Audit & Logging** — all attempts are recorded (via CloudTrail, SIEM, etc.).  

### Example in AWS
- User logs into AWS Console → **Authentication successful**.  
- User requests to delete an S3 object → **Request**.  
- IAM checks policies: is `s3:DeleteObject` allowed? → **Authorization**.  
- If allowed ✅ → object deleted. If denied ❌ → request blocked.  
- Result is logged in **CloudTrail**.  

## 🚀 Next Steps
- Add AWS IAM policy JSON examples (read-only vs delete).  
- Extend project with SSO + MFA lab.  
- Automate IAM checks using Python (Boto3).  

