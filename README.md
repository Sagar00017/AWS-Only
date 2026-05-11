Q2 — IAM Access Management for ABCDocs
Part 1: Login to AWS Console
Open AWS Console
AWS Console
Click Sign In to Console
Login using your AWS root account or lab account.
Part 2: Open IAM Service

In AWS Console search bar, type:

IAM

Open Amazon Web Services IAM service.
Part 3: Create IAM Group — Developers

In left panel click:

User groups

Click:

Create group

Group name:

Developers

Under “Attach permissions policies” search:

AmazonS3FullAccess

Select checkbox for:

AmazonS3FullAccess

Click:

Create group

Part 4: Create IAM Group — Auditors

Again click:

Create group

Group name:

Auditors

Search policy:

AmazonS3ReadOnlyAccess
Select checkbox.

Click:

Create group

Part 5: Create IAM User — Dev-user

In left panel click:

Users

Click:

Create user

Username:

Dev-user
Click Next
Set Permissions for Dev-user

Choose:

Add user to group

Select group:

Developers

Click:

Next

Click:

Create user

Part 6: Create IAM User — Audit-user

Click:

Create user

Username:

Audit-user

Click:

Next

Set Permissions for Audit-user

Select:

Add user to group

Select group:

Auditors

Click:

Next

Click:

Create user

Part 7: Enable Console Login for Both Users

You must create passwords so users can login.

For Dev-user

Open user:

Dev-user

Go to:

Security credentials

Scroll to:

Console sign-in

Click:

Enable console access

Choose:

IAM user
Set custom password or auto-generated password.

Optional:
Uncheck:

User must create a new password at next sign-in

Click:

Enable console access

For Audit-user

Repeat same steps.

Part 8: Verify Permissions
Verify Developers Group Access

Developer should:

Upload files to S3
Read files from S3
Verify Auditors Group Access

Auditor should:

Only view/download S3 files
Cannot upload/delete
Part 9: Configure IAM Password Policy

In IAM left panel click:

Account settings

Scroll to:

Password policy

Click:

Edit

Configure:
Minimum password length

Set:

10 characters
Password requirements

Enable:

Require at least one uppercase letter
Require at least one lowercase letter
Require at least one number
Require at least one non-alphanumeric character

Click:

Save changes

Part 10: Enable MFA for Dev-user
Step-by-step

Open:

IAM → Users → Dev-user

Open:

Security credentials

Under:

Multi-factor authentication (MFA)

Click:

Assign MFA device

Configure MFA Device

Device name:

Dev-user-MFA

MFA device type:

Authenticator app

Click:

Next

Use Mobile Authenticator App

Install any app:

Google Authenticator
Microsoft Authenticator
Complete Setup
Scan QR code using app.
Enter:
MFA code 1
MFA code 2

Click:

Add MFA

Part 11: Enable MFA for Audit-user

Repeat same steps.

Part 12: Demonstrate Login Using IAM Credentials
Find IAM Login URL

In IAM dashboard look for:

AWS account ID

Click:

IAM sign-in URL

Example:

https://123456789.signin.aws.amazon.com/console
Login as Dev-user
Open IAM login URL.
Enter:
Username
Dev-user
Password

(Password you created)

Enter MFA code.

Click:

Sign in

Login as Audit-user

Repeat same process.

Q3 — Monitoring AWS Activities Using CloudTrail, CloudWatch, SNS
Part 1: Enable AWS CloudTrail
Open CloudTrail

Search:

CloudTrail
Open Amazon Web Services CloudTrail.
Create Trail

Click:

Create trail

Trail name:

ABCDocs-Trail

Storage location:

Choose:

Create new S3 bucket

Bucket name example:

abcdocs-cloudtrail-logs
Keep defaults for rest.

Click:

Create trail

Part 2: Verify CloudTrail Logs in S3
Open S3

Search:

S3
Open Amazon Web Services S3.
Open bucket created by CloudTrail.
Verify Logs

Path usually:

AWSLogs/account-id/CloudTrail/

You should see .gz log files.

Part 3: Create CloudWatch Alarm for EC2 CPU > 80%
Important Requirement

You need:

One running EC2 instance

If not available:

Open EC2 service
Launch instance
Keep default Amazon Linux
Instance type:
t2.micro
Launch instance.
Create CPU Alarm

Open:

CloudWatch

Left panel:

Alarms

Click:

Create alarm

Select Metric

Click:

Select metric

Choose:
EC2
Click:
Per-Instance Metrics
Select:
CPUUtilization

for your instance.

Click:

Select metric

Configure Threshold
Statistic:
Average
Period:
5 minutes
Threshold type:
Static
Whenever CPUUtilization is:
Greater than 80

Click:

Next

Part 4: Create SNS Topic
Open SNS

Search:

SNS
Open Amazon Web Services SNS.
Create Topic

Click:

Topics

Click:

Create topic

Type:
Standard
Name:
ABCDocs-Alerts

Click:

Create topic

Part 5: Add Email Subscription to SNS
Create Subscription
Open created topic.

Click:

Create subscription

Protocol:
Email
Endpoint:

Enter your email address.

Click:

Create subscription

Confirm Email
Open your email inbox.
Find SNS confirmation mail.

Click:

Confirm subscription

Without confirmation, alerts will not work.

Part 6: Attach SNS to CPU Alarm
Continue Alarm Setup
Return to CloudWatch alarm creation.
Under notification choose:
In alarm
Select existing SNS topic:
ABCDocs-Alerts

Click:

Next

Alarm name:
High-CPU-Alarm

Click:

Create alarm

Part 7: Create High Network Traffic Alarm
Create Another Alarm
CloudWatch → Alarms

Click:

Create alarm

Select Metric
EC2
Per-Instance Metrics

Select either:

NetworkIn

or

NetworkOut
Configure Threshold

Example:

Greater than 10000000

(10 MB traffic)

Attach SNS
Choose:
ABCDocs-Alerts
Alarm name:
High-Network-Traffic

Click:

Create alarm

Part 8: Test Alarm
Generate CPU Load

Connect to EC2 instance.

Run:

yes > /dev/null

This increases CPU usage.

Check Alarm
Open CloudWatch.
Alarm state should become:
In Alarm
SNS sends email notification.
Expected Final Output

You should finally have:

IAM
Developers group
Auditors group
Dev-user
Audit-user
Password policy enabled
MFA enabled
