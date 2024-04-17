
Our development stack consists of a number of Amazon Web Services including [Lighsail](https://github.com/Cookiesaurus/toolshed-app/wiki/Development-Stack#amazon-lightsail), [IAM](https://github.com/Cookiesaurus/toolshed-app/wiki/Development-Stack#amazon-identity-and-access-management-iam), and [S3](https://github.com/Cookiesaurus/toolshed-app/wiki/Development-Stack#amazon-s3). Additionally, the coding frameworks which include [Node.js](https://github.com/Cookiesaurus/toolshed-app/wiki/Development-Stack#nodejs), [CSS](https://github.com/Cookiesaurus/toolshed-app/wiki/Development-Stack#css), [Python](https://github.com/Cookiesaurus/toolshed-app/wiki/Development-Stack#python), and [MySQL](https://github.com/Cookiesaurus/toolshed-app/wiki/Development-Stack#mysql) have all been used some fashion throughout development. Below you will find information regarding each portion of the development stack.

## Amazon Lightsail
Amazon Lightsail is A Virtual Private Service (VPS) provider allowing developers the ability to quickly and easily build and cloud host web applications. The new SEAC Tool Shed application uses both a **Lightsail Instance**, which acts as a server hosting the publicly-accessible application and a **Lightsail Database**, which hosts all SEAC Tool Shed information including user accounts, tools, and transactions. More information regarding Lightsail can be found [here](). 
> [AWS Lightsail Home Page](https://aws.amazon.com/lightsail/)

## Amazon Identity and Access Management (IAM)
When using Amazon Web Services, there are ways to manage who has access to AWS resources and what they can do. As such, Amazon's Identity and Access Management (IAM) tool facilitates the management of user privileges with regard to any AWS resource. For each member of the development team, specific user accounts have been carefully constructed to allow them access to all necessary AWS resources. These privileges are crucial  when accessing both the Lightsail and S3 tools. More information regarding IAM can be found [here]().
> [IAM Home Page](https://aws.amazon.com/iam/?nc=sn&loc=0)

## Amazon S3
Tool images and Tool manuals are crucial items key in the current Tool Shed system. In order to store these images, Amazon's S3 buckets can be handy. Amazon S3 is a simple object storage platform. By using S3, all current and future tool images and manuals can be securely and safely stored. More information regarding S3 can be found [here]().
> [Amazon S3 Home Page](https://aws.amazon.com/s3/)

## Node.js
Node.js is a JavaScript based development framework used to build all of our application user facing pages and interfaces. Additionally, Node.js is used to handle all of our back-end logic when we establish connections between Square's payment API and our MySQL database. - [Node.js Home Page](https://nodejs.org/en)

## CSS
Cascading Style Sheets are used as styling and design tools for our front-end interfaces. - [CSS Home Page](https://www.w3.org/Style/CSS/Overview.en.html)

## Python
A programming language utilized for scripting purposes. Here, python scripts are utilized for data migration purposes. - [Python Home Page](https://www.python.org/)

## MySQL
A relational database management system. MySQL is used to create the Tool Shed database holding all tool, user, and transaction data. - [MySQL Home Page](https://www.mysql.com/)