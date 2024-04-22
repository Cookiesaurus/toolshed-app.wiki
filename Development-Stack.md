# What is the Development Stack?
A development stack is the combination of technologies, programming languages, frameworks, libraries, and tools used to deploy some software or application. Our development stack includes specific [Amazon Web Services](https://aws.amazon.com/):
* [Lightsail](https://github.com/Cookiesaurus/toolshed-app/wiki/Development-Stack#amazon-lightsail)
* [Identity and Access Management (IAM)](https://github.com/Cookiesaurus/toolshed-app/wiki/Development-Stack#amazon-identity-and-access-management-iam) 
* [Simple Storage Service (S3)](https://github.com/Cookiesaurus/toolshed-app/wiki/Development-Stack#amazon-s3)

Additionally, the coding frameworks and languages used are: 

* [Node.js](https://github.com/Cookiesaurus/toolshed-app/wiki/Development-Stack#nodejs)
* [CSS](https://github.com/Cookiesaurus/toolshed-app/wiki/Development-Stack#css)
* [Python](https://github.com/Cookiesaurus/toolshed-app/wiki/Development-Stack#python) 
* [MySQL](https://github.com/Cookiesaurus/toolshed-app/wiki/Development-Stack#mysql)
* [Square](https://github.com/Cookiesaurus/toolshed-app/wiki/Development-Stack#square) 

All technologies described above have been used in some fashion throughout development. Below you will find brief information regarding each portion of the development stack.

## Amazon Lightsail
Amazon Lightsail is a Virtual Private Service (VPS) provider allowing developers the ability to quickly and easily build and cloud-host web applications. The new SEAC Tool Shed application uses both a **Lightsail Instance**, which acts as a server hosting the publicly-accessible application, and a **Lightsail Database**, which hosts all SEAC Tool Shed information including user accounts, tools, and transactions. More information regarding Lightsail can be found [here](https://github.com/Cookiesaurus/toolshed-app/wiki/Accessing-the-Development-Stack#amazon-lightsail). 
> [AWS Lightsail Documentation](https://docs.aws.amazon.com/lightsail/?icmpid=docs_homepage_compute)

## Amazon Identity and Access Management (IAM)
When using Amazon Web Services, there are ways to manage who has access to AWS resources and what they can do. As such, Amazon's Identity and Access Management (IAM) tool facilitates the management of user privileges with regard to any AWS resource. For each member of the development team, specific user accounts have been carefully constructed to allow them access to all necessary AWS resources. These privileges are crucial  when accessing both the Lightsail and S3 tools. More information regarding IAM can be found [here](https://github.com/Cookiesaurus/toolshed-app/wiki/Accessing-the-Development-Stack#amazon-iam).
> [IAM Documentation](https://docs.aws.amazon.com/singlesignon/?icmpid=docs_homepage_security)

## Amazon S3
Tool images and Tool manuals are crucial items key in the current Tool Shed system. In order to store these images, Amazon's S3 buckets can be handy. Amazon S3 is a simple object storage platform. By using S3, all current and future tool images and manuals can be securely and safely stored. More information regarding S3 can be found [here](https://github.com/Cookiesaurus/toolshed-app/wiki/Accessing-the-Development-Stack#amazon-s3).
> [Amazon S3 Documentation](https://docs.aws.amazon.com/s3/?nc2=h_ql_doc_s3)

## Node.js
Node.js is a JavaScript based development framework used to build all of our application's user facing pages and interfaces. Additionally, Node.js is used to handle all of our back-end connections between Square's payment API and our MySQL database. More information regarding Node.js and can be found [here](https://github.com/Cookiesaurus/toolshed-app/wiki/Accessing-the-Development-Stack#nodejs).
> [Node.js Documentation](https://nodejs.org/docs/latest/api/)

## CSS
Cascading Style Sheets are a styling language used on web pages to apply designs to make web pages look, well pretty. Our front-end interfaces are no exception as they use custom CSS files to stylize each and every user facing page. More information regarding CSS and can be found [here](https://github.com/Cookiesaurus/toolshed-app/wiki/Accessing-the-Development-Stack#css).
> [CSS Documentation (W3Schools)](https://www.w3schools.com/css/default.asp)

## Python
Python is programming language praised for its utility with regard to scripting purposes. Scripting refers to the automation of certain processes and, in this applications case, Python has been used to automate the data migration process from the current system to the new system. More information regarding Python and can be found [here](https://github.com/Cookiesaurus/toolshed-app/wiki/Accessing-the-Development-Stack#python).
> [Python v3.12.3 Documentation](https://docs.python.org/3/)

## MySQL
A need for a database system to manage all of the current Tool Shed data is extremely important. As such, MySQL, a relational database management system is implemented to create and manage all database functionality for user, tool, and transaction information. More information regarding Python and can be found [here](https://github.com/Cookiesaurus/toolshed-app/wiki/Accessing-the-Development-Stack#mysql).
> [MySQL v8.0 Documentation](https://dev.mysql.com/doc/refman/8.0/en/)

## Square
Payment integration is a crucial requirement for the new Tool Shed application. As such, our team utilized Square to facilitate all payment transactions. Throughout the application, a number of command calls are used, calling the Square API to facilitate payments, upgrades, and cancellations. More information regarding Python and can be found [here](https://github.com/Cookiesaurus/toolshed-app/wiki/Accessing-the-Development-Stack#square-access).
> [Square Documentation](https://developer.squareup.com/docs)