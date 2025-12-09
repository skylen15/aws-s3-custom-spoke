## Before you begin
1. You will need an AWS Account as root user.
2. You need permissions in AWS to create an S3 bucket and an IAM user/policy.
3. In ServiceNow instance, you must have the following steps: REST, Payload Builder, Script, Dynamic Inputs. Install Integration Hub Enterprise pack.

## Instruction

### Step 1: Create an S3 Bucket
1. Navigate to S3. Go to the AWS Management Console. In the Services menu, select S3 under Storage
2. In the Amazon S3 dashboard, click the Create bucket button.
3. Configure Your Bucket
- Select the desired AWS Region.
- Choose General purpose as the Bucket type.
- Enter a unique Bucket name.
- Click Next to continue.

### Step 2: Create an IAM User and Policy
1. Go to the IAM Dashboard from the AWS Management Console.
2. On the left-hand menu, select Users.
3. On the Users page, click Create user.
4. Define User Details
- Enter a User name (e.g., my-test-bucket-user).
- Leave console access unchecked for programmatic access only.
- Click Next to continue.
5. Set Permissions
- Under Set permissions, select Attach policies directly.
- Add AmazonS3FullAccess and AmazonEC2ReadOnlyAccess policy.

### Step 3: Generate Access Keys
1. Use the Users search box to find your newly created user. Click on the user name to view the details.
2. Navigate to the Security credentials tab.
3. Under Access keys, click on Create access key.
4. Select the third-party service option. Click Next to continue.
5. Optionally add a description for the access key. Click Create access key.
6. Copy the Access key and Secret access key. Store them securely, as you will need these keys to access the S3 bucket programmatically. You can also download the keys as a CSV file. Click Done when finished.

### Step 4: Install application with source control
1. Copy url of this git repo.
2. Follow this [guide](https://developer.servicenow.com/dev.do#!/learn/learning-plans/zurich/servicenow_application_developer/app_store_learnv2_devenvironment_zurich_importing_an_application_from_source_control).

### Step 5: Create AWS Credentials record
1. Navigate to All > Connections & Credentials > Connection & Credential Aliases.
2. Open for the alias record for Amazon S3 with ID: **x_707440_aws_s3.Amazon_S3**.
3. From the Credentials tab, click New.
4. Select AWS Credentials.
5. On the form, fill these values.
   
| Field                    | Value required                                                                      |
|--------------------------|-------------------------------------------------------------------------------------|
| Name                     | Name to uniquely identify the connection record. For example, enter S3 Credentials. |
| Active                   | Select Active to use the credential record.                                         |
| Access Key ID            | Access Key ID of your AWS account created at step 3.                                |
| Secret Access Key        | Secret Access Key of your AWS account created at step 3.                            |
| Credential alias         | x_707440_aws_s3.Amazon_S3                                                           |
| Authentication Algorithm | Custom authentication algorithm for outbound signing requests. Select AWS S3 Auth.  |

6. Click Submit.
