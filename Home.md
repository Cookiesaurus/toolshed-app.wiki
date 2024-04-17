## 👋 Welcome to the SEAC Tool Shed Wiki!

The SEAC Tool Shed application is an interface and database application for the Tool Shed program of the [Southeast Area Coalition (SEAC)](https://seacrochester.org/). The application is meant to handle user, transaction, and system information; to increase efficiency and decrease cost; and to provide a platform for the program's continued growth. Our [Deployment Plan]() contains all relevant information on installation and initial setup of the application.

Here's where you can find tutorials for the setup and operation of this application, as well as project documentation for technical aspects. See the sidebar for links to each page.

## Development Stack

The new SEAC Tool Shed database website application uses a number of applications and programming frameworks which make up the development stack. Our application makes use of Amazon Web Services in combination with Node.js, CSS, Python, and MySQL. For more information regarding the development stack, please see travel view the [Development Stack]() page.

The following Amazon services have all been utilized in some fashion:

> * **Amazon Lightsail** - A Virtual Private Service (VPS) provider allowing developers to quickly and easily build and host cloud applications. > [AWS Lightsail Home Page](https://aws.amazon.com/lightsail/)
> * **Amazon Identity and Access Management** (IAM) - A user management tool allowing user to specify privileges and manage other Amazon Web Service users. - [IAM Home Page](https://aws.amazon.com/iam/?nc=sn&loc=0)
> * **Amazon S3** - A simple object storage platform facilitating object storage (tool images and manuals). - [Amazon S3 Home Page](https://aws.amazon.com/s3/)

Furthermore, the following programming languages and frameworks have been used throughout the course of development, which combine to make up our application:

> * **Node.js** - JavaScript based development framework used to build the user facing portion of the application. Additionally, Node.js is used to handle all of our back-end logic establishing connections between Square's payment API and our MySQL database. - [Node.js Home Page](https://nodejs.org/en)
> * **CSS** - Cascading Style Sheets are used as styling and design tools for our front-end interfaces. - [CSS Home Page](https://www.w3.org/Style/CSS/Overview.en.html)
> * **Python** - A programming language utilized for scripting purposes. Here, python scripts are utilized for data migration purposes. - [Python Home Page](https://www.python.org/)
> * **MySQL** - A relational database management system. MySQL is used to create the Tool Shed database holding all tool, user, and transaction data. - [MySQL Home Page](https://www.mysql.com/)

For more details on the protocol stack, please click on the links associated with each item described above.

## Deployment Procedure
The deployment procedure shall describe the steps necessary to ensure the new application runs smoothly using our established framework. Described below are two ways to deploy the application, each of which are for different circumstances.

> ### Amazon Deployment Procedure
Click here to learn about the Amazon deployment process.

> ### Localhost Deployment Procedure
Click here to learn about the Localhost deployment process.

## ⚙️ System Documentation
This documentation is for developers and system administrators. These pages contain descriptions of the application's technical systems:
* [**Database Schema**](https://github.com/Cookiesaurus/toolshed-app/wiki/Database-Schema): Schema diagram and table descriptions.
* [**Directory Information**](https://github.com/Cookiesaurus/toolshed-app/wiki/Back%E2%80%90End-Information): Site and data directories and their contents.
* [**Front-End Information**]
* [**Back-End Information**]

## 📚 System Tutorials
These pages contain tutorials for a new user to setup and operate this application:
* [**User Management**](https://github.com/Cookiesaurus/toolshed-app/wiki/user-management): Create, view, edit, and delete User Accounts.
* [**Tool Management**](): Create, view, edit, and delete Tool items.
* [**Loan Management**](): Initiate, cancel, refund, and resolve Loans.
* [**Report Management**](): Create, view, schedule, and manage reports.
* [**Site Configuration**](): Adjust and update website information and displays.


<br>