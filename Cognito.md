Create and Configure Cognito:

Create Pool, name it my-users-pool.
Create App client, name it my-users-pool-clients.
Write down the pool name, pool Id, client name and app clients id.

Notes 
  * Enable MFA if needed.
  * You can use the trigger for more security
  * For development we will let user register themselves, on production you might restrict registration by the administrators only (on Policies -> check "Only allow administrators to create users").
  * If MFA enabled, a Role to allow Amazon Cognito to send SMS messages must be created.

Open Cognito from the Security, Identity, & Compliance group in AWS console
![](https://raw.githubusercontent.com/farassadek/AWS-ssm-console/master/Documentation/images/cognito/1.png)
 
![](https://raw.githubusercontent.com/farassadek/AWS-ssm-console/master/Documentation/images/cognito/2.png)
 

Select Manage User Pools
 ![](https://raw.githubusercontent.com/farassadek/AWS-ssm-console/master/Documentation/images/cognito/3.png)
Select Create a user pool
![](https://raw.githubusercontent.com/farassadek/AWS-ssm-console/master/Documentation/images/cognito/4.png)
 Name the user pool and review defaults 
![](https://raw.githubusercontent.com/farassadek/AWS-ssm-console/master/Documentation/images/cognito/5.png)
Choose the password strength desired and other sign in behavior.
![](https://raw.githubusercontent.com/farassadek/AWS-ssm-console/master/Documentation/images/cognito/6.png)
Select Username to sign in with an email and select email attribute checkbox.
![](https://raw.githubusercontent.com/farassadek/AWS-ssm-console/master/Documentation/images/cognito/7.png)
Turn MFA off (optional) and select email for verification.
![](https://raw.githubusercontent.com/farassadek/AWS-ssm-console/master/Documentation/images/cognito/8.png)
Review default and create the pool. Take a note of the Pool Id and Pool ARN which will be
required later. Also, note the region that your User Pool is created in.

Select App clients from the left panel,
Select Add an app client,
Enter App client name, 
Un-select Generate client secret,
Select Create app client.
![](https://raw.githubusercontent.com/farassadek/AWS-ssm-console/master/Documentation/images/cognito/9.png)	
Take note of the App client id.





