Create and Configure API Gateway:

Create API Gateway, name it tasks-api.

Notes:
  1) Authorizers: 
     From Cognito get the user pool name
  2) Authorization
    a) Userpool 
    b) Client ID auth pool
 ![](https://raw.githubusercontent.com/farassadek/AWS-ssm-console/master/Documentation/images/apigateway/1.png)
  2) Post and Get
    a) In method request settings Select the name of the Authorization created in step 1
 ![](https://raw.githubusercontent.com/farassadek/AWS-ssm-console/master/Documentation/images/apigateway/2.png)
    b) In integration request, then select Use Lambda and use Lambda proxy integration
 ![](https://raw.githubusercontent.com/farassadek/AWS-ssm-console/master/Documentation/images/apigateway/3.png)
  3) enable CORS (Access-Control-Allow-Origin)

From the AWS console, select API Gateway from the list of services.

Select Create API. Select REST API and give it a name.
 ![](https://raw.githubusercontent.com/farassadek/AWS-ssm-console/master/Documentation/images/apigateway/4.png)

Then select Create API.

From root path, from Actions, Create Resource and name it same names as lambda functions. Each has a Method as shown below.
![](https://raw.githubusercontent.com/farassadek/AWS-ssm-console/master/Documentation/images/apigateway/5.png)
 

For configuring each method, follow the steps in notes above.
