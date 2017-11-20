### About

An analysis of several cloud environment options for deployment of the toro-net website.

### Scores

Metric | AWS | Azure | DigitalOcean | Google App Engine | Heroku | IBM Cloud
----- | ----- | ----- | ----- | ----- | ----- | ----- |
Support | 5.0 | 4.5 | 2.5 | TBD | 3.0 | 3.0
Features | 5.0 | 3.5 | 4.0 | TBD | 3.5 | 4.0
Uptime | TBD | 2.0 | 5.0| TBD | TBD | TBD
Value / Cost | 3.0 | 3.0 | 3.0 | 4.0 | 3.0 | 3.0 
DB Style | 4.0 | 2.0 | 3.0 | TBD | 3.0 | 4.0
Storage | 3.5 | 4.0 | 4.0 | 3.0 | 3.0 | 4.0
UI / Usability | 4.0 | 5.0 | 4.0 | 4.0 | 4.0 | 3.0
Migration | TBD | 4.5 | TBD | 2.0 | TBD | 4.0
Deployment | 4.0 | 4.0 | TBD | 3.0 | 5.0 | 4.0
Average | TBD | 3.6 | TBD | TBD | TBD | TBD


### Details

#### AWS

Metric | Notes
--- | ---
Support | Great support
Supported platforms | .NET, Ruby, NodeJS, Go, Docker, PHP, Python
Features | Various deployment options and ability to roll back to previous version; Full control over app health or servers changes with email notifications; Quick restart of app servers with a single command; Adaptive load balancing spreads out incoming app traffic across instances automatically; Automatic scaling of your web application based on its particular needs and defined conditons.
Cost | Free for small projects to start with; As part of the AWS Free Usage Tier, you can get started with Amazon S3 for free. Upon sign-up, new AWS customers receive 5 GB of Amazon S3 storage in the Standard Storage class, 20,000 Get Requests, 2,000 Put Requests, and 15 GB of data transfer out each month for one year.
Target clients | Startups, Medium Businesses, Large Enterprise
DB style | RDS, RedShift, SimpleDB, DynamoDB
Storage | First 50 TB / month	$0.023 per GB	$0.0125 per GB	$0.004 per GB
Scalability | Scale and flexibility are bound by the size of budget
UI / Usability | Really good and simple console
Deployment | Can use the automated deployment, or roll your own

#### Azure
Metric | Notes
--- | ---
Support | 33,378 stackoverflow questions, 1 conference per year, 100 webinars and podcast per year, holds 9% of the cloud computing market.
Features | Marketplace has large number of items providing features ranging from virtual machine images, virtual machine extensions, APIs, applications, and Machine Learning services.
Uptime | 10 issues documented this year, 39.77hrs downtime in 2017
Value | Running 1VM at 3.5GB RAM and 50GB temp storage is $0.077/hr, $0.055 per write, $0.004 per read, $2.08 for 100GB storage. Usage bills per minute, SQL storage cheaper, noSQL DB pricing more complex and potentially expensive, possible discount for running linux.
DB style | Supports 2 DB nativity, extensive support and features for SQL, only 2 noSQL engines, can run MongoDB but initially more complicated.
Storage type | Supports restAPI, batch imports, has blob storage units 1TB in size.
Compute instances | Supports 9 types of VMs, 52 instance types with 2843 disk images but only 2 Ubuntu 16.04 instances.
Security | Achieves same security standard as AWS, has a security development life cycle, exposing security at every step, builds on OSA SQL security knowledge. Does not allow controlled access at the file level only folder
UI / Usability | Good UI for developers, good for those that do not prefer the console.
Migration | Provides tool and a road map for easy migration and optimization. https://www.youtube.com/watch?v=ZybZrdpWaKY&feature=youtu.be
Deployment | Easy deployment, additional deployment support for windows technologies (can easily push for production using powershell or Visual studios), requires less involvement for DevOps, good for continuous deployment.




