# Development Stack Access Instructions
This page contains all of the necessary information for accessing each portion of the development stack. Apart from tutorials on access, each section will describe typical actions or tasks that can be accomplished using each portion of the stack. Please refer to the necessary sections below to learn more about each portion of the stack.

## Amazon Services
Listed below are tutorials for accessing each portion of our custom Amazon environment. In order to begin, it's important to first have access to an AWS account. For the sake of this tutorial, an IAM account has been created already for members of the Tool Shed to use. To login to AWS, visit the [Amazon Web Services' Login Page](https://signin.aws.amazon.com/signin?redirect_uri=https%3A%2F%2Fconsole.aws.amazon.com%2Fconsole%2Fhome%3FhashArgs%3D%2523%26isauthcode%3Dtrue%26nc2%3Dh_ct%26src%3Dheader-signin%26state%3DhashArgsFromTB_us-east-2_ac0bf1af59c2f533&client_id=arn%3Aaws%3Asignin%3A%3A%3Aconsole%2Fcanvas&forceMobileApp=0&code_challenge=709gF9qIMYqojR2ulE9WX9r0LtDEABiHG8yYy_KfWXs&code_challenge_method=SHA-256). From here, click on the **IAM User** option. 

<img width="1258" alt="IAM Sign In Part 1" src="https://github.com/Cookiesaurus/toolshed-app/assets/55499700/da7845c7-78ab-4b31-a4f7-8bbd3c610d37"/>


Within the text box labeled "Account ID (12 digits) or account alias", enter the following number: **939999126413**. This value is associated to the root user account for The Handymen's Amazon environment. Once this is entered, press the "Next" button. 

<img width="1276" alt="IAM User Sign In Part 2" src="https://github.com/Cookiesaurus/toolshed-app/assets/55499700/b6e68584-d0c9-4f8e-805e-642342bfd3a6">

From here, sign in as the following pre-created user. Make sure all credentials are entered EXACTLY as they appear below:

**Username:** seactoolsheduser

**Password:** SeacToolShed!

After typing in these credentials, log in, and after verification, you're now signed into The Handymen's custom AWS environment! You should see a dashboard similar to the following below:

<img width="1280" alt="AWS Dashboard" src="https://github.com/Cookiesaurus/toolshed-app/assets/55499700/c567efe2-da69-4197-bf89-b75b9571e63c">

From this dashboard, you'll be able fully access each part of the AWS environment. In subsequent sections, more detail will be revealed regarding each AWS technology used in this application.

## Amazon Lightsail
Amazon Lightsail is A Virtual Private Service (VPS) provider currently hosting both our web application and database system. The following instruction will guide you through how to access and manage your Lightsail instance. To reach the AWS Lightsail dashboard, a few options are available. Near the top of the AWS dashboard, a search bar appears. In the search bar, you can type "Lightsail" to travel to the dashboard. Additionally, Lightsail has been added as a favorite service, meaning it now is pinned below the search bar. Pressing this button will also allow you to reach the Lightsail dashboard.

<img width="1280" alt="Lightsail Search" src="https://github.com/Cookiesaurus/toolshed-app/assets/55499700/72368768-b73f-4a20-b6bc-db9b674ae0cb">

### Lightsail Node.js Instance
The Amazon Node.js instance is the server currently hosting the web application. To access the Node.js instance, press the "Instances" tab near the left side of the dashboard. 

<img width="1280" alt="Lightsail Instance" src="https://github.com/Cookiesaurus/toolshed-app/assets/55499700/1f8f81b7-e7c2-4a2f-9993-9d61e4478853">

Once clicked, you'll see the Lightsail instance named "SEAC-Tool-Shed-App". To gain more information about this Node.js instance, click on the instance name. Here, the Node.js server application can be managed. There are a number of tabs which showcase important information regarding the Node.js instance.

#### Connect

<img width="367" alt="Connect" src="https://github.com/Cookiesaurus/toolshed-app/assets/55499700/1c640edf-1616-4c77-ac1f-7cb83ff878f6">

On the "Connect" page, a number of important areas are highlighted relevant to the Node.js server running our application. In red, we can see important metrics related to the database including system memory, the number of CPUs, and total storage. In orange, we see important information regarding application connectivity. The app is running on the static ip address of 52.90.91.143. Additionally, our application is running off port 3000 meaning entering [https://52.60.91.143:3000](https://52.60.91.143:3000) into any search bar will bring up our application interfaces. Lastly, in green, we see information regarding how we both connect to the Node.js application, using both the ip address above, or secure shell (SSH). Pressing the "Connect Using SSH" button will establish a terminal connection to the Node.js instance, allowing a user to manage the service directly via the terminal.

#### Metrics

The "Metrics" page contains a graph viewer where you can observe the performance of the Node.js application system. These metrics include CPU utilization, network traffic, and more. Lastly, if needed alarms can be added which can be customized to send emails or text messages when certain criteria related to the database is met such as low memory or low storage.

#### Snapshots

The "Snapshots & restore" page allows you to manually create database backups. Additionally, the emergency restore feature allows you to restore your database to from. The database status and data is also captured on a weekly basis.

#### Storage

The "Storage" tab allows a user to manage the instance's allotted storage. The value for storage is dependent on the Lightsail being used; however, more disks can be attached the instance to increase storage.

#### Networking

The "Networking" tab allows a user to manage the IPv4 or IPv6 networking addresses associated with the Lightsail instance. Here, firewalls can be created to restrict or allot certain types of traffic while static or dynamic ip addressing can be set. It's recommended to continue with static ip use to ensure the ip of the instance remains the same throughout its lifespan. Additionally, firewall rules allowing for SSH, HTTPS, HTTP, and MySQL connections must be in place. A custom rule is also created on port 3000 to ensure users can connect to the running application.

#### Domains

Lastly, the "Domains" tab allows for custom domains related to the instance. This tab can be ignored as it has no practical application for this service.

### Lightsail MySQL Database 
Amazon Lightsail also supports the MySQL database storing all user, tool, and transaction information. To get more information regarding the structure of the database, please visit the [Database Schema Information page](https://github.com/Cookiesaurus/toolshed-app/wiki/Database-Schema-Information) page. In order to access your current database instance, press the "Databases" tab near the left side of the dashboard.

<img width="1280" alt="Lightsail Database" src="https://github.com/Cookiesaurus/toolshed-app/assets/55499700/8a6c041a-72b5-47f0-a812-a90cb6f978c8">

Once clicked, you'll be able to see the Lightsail database named "SEAC-Tool-Shed-Database". To gain more information about this database instance, click on the database name. Here, the Lightsail database can be managed. There are a number of tabs which contain important information regarding the current database instance.

#### Connect

<img width="512" alt="Database Dashboard" src="https://github.com/Cookiesaurus/toolshed-app/assets/55499700/1f26d3a4-3be4-4aec-bde4-3c4d0affde61">

On the "Connect" page, a number of important areas are highlighted above. In green, we can see a number of important metrics related to the database including system memory, the number of CPUs, and total storage. Here, we can also stop or reboot our database instance. In blue, we can see login information for how to connect to the database through secure shell (SSH) or other means. More on this will come later when using [MySQL Workbench](https://github.com/Cookiesaurus/toolshed-app/wiki/Accessing-the-Development-Stack#mysql-workbench). Lastly, in red, we can see the database endpoint and port. These will be used in our application code in order to connect and make calls to the database to lookup, insert, delete, and update any data.

#### Logs & History

On the "Logs & history" page, metrics regarding error logs. Additional logs can be enabled; however, this may impact read and write performance of the database and as a result, these logs are currently disabled. They can be re-enabled at any time.

#### Metrics

The "Metrics" page contains a graph viewer where you can observe the performance of the database system. These metrics include CPU utilization and Database connections. More reports can also be observed. Lastly, if needed alarms can be added which can be customized to send emails or text messages when certain criteria related to the database is met such as low memory or low storage.

#### Networking

The "Networking" page to modify network security related to your database instance. To ensure all users are able to access your database, the networking option slider must be set to allow public access. This will ensure all users can properly access all applicable system information stored here.

#### Snapshots & restore

The "Snapshots & restore" page allows you to manually create database backups. Additionally, the emergency restore feature allows you to restore your database to from. The database status and data is also captured on a weekly basis.

#### Tags

The "Tags" page uses tags to filter and organize your resources in the Lightsail console. Our Lighsail instance doesn't use tags and as such, this tab should be avoided.

#### Delete

The "Delete" pages allows those with access to delete the database. WARINING - If this button is pressed, all database data will be deleted with no guaranteed recovery! Proceed with caution with this option.

## Amazon IAM
Amazon IAM is a user management tool within AWS to allow or restrict certain actions among users unique to a specific organization. During development, all team members were given accounts with certain prviliges to allow them to complete certain development requirements. For SEAC Tool Shed admins, the account used for signing into AWS has been crafted to provide all the necessary privileges needed to manage the instance. To reach the IAM dashboard, a few options are available. Near the top of the AWS dashboard, a search bar appears. In the search bar, you can type "IAM" to travel to the dashboard. Additionally, IAM has been added as a favorite service, meaning it now is pinned below the search bar. Pressing this button will also allow you to reach the IAM dashboard. The IAM dashboard displays information regarding all users. In the image below, we can see our organization has nine total users, all within the same user group, with specific roles and policies attached to each.

<img width="1280" alt="IAM" src="https://github.com/Cookiesaurus/toolshed-app/assets/55499700/ebf43e18-eb21-42c4-9661-215c189714df">

If more users needed to be created specifically within the AWS environment, it would need to be done here. The "Access Management" tab contains all of the user groups, users, roles, and policies associated for each user in the system. By default, these privileges would never need to be modified and as such, this instruction seeks to simply state where account privileges can be found.

## Amazon S3
Amazon S3 bucket services allow for easily created and scalable storage solutions inside the AWS environment. For the case of the SEAC Tool Shed, tool images and manuals are stored in an S3 bucket. To reach the S3 dashboard, a few options are available. Near the top of the AWS dashboard, a search bar appears. In the search bar, you can type "S3" to travel to the dashboard. Additionally, S3 has been added as a favorite service, meaning it now is pinned below the search bar. Pressing this button will also allow you to reach the S3 dashboard. The S3 dashboard currently displays the bucket named "seactoolshedimages" which contains all image and manual data related to the SEAC Tool Shed. Clicking the name will enter you into the bucket, allowing you to see each and every piece of information stored here. While not recommend, images could be added or deleted here; however, its recommended to instead upload these images through the app to ensure the correct images are reflected in the correct tool product pages.

<img width="1280" alt="S3 Bucket" src="https://github.com/Cookiesaurus/toolshed-app/assets/55499700/35659f69-6ba7-491b-850c-af12df08a0a9">


## Programming Languages

### Node.js
Node.js is the programming framework used power our entire application. With Node.js, our team is able to not only create carefully layer web pages, but we are able to handle all logical calls needed to our database systems. In order to install Node.js, first travel to the [Node.js releases](https://github.com/nodists/nodist/releases) page. Here, download the file named [NodistSetup-0.10.3.exe](https://github.com/nodists/nodist/releases/download/v0.10.3/NodistSetup-0.10.3.exe). Once this file is installed, run through the installer wizard to install Node.js. Once complete, Node.js will be installed on your machine.

### CSS
Cascading Style Sheets are a styling language used to apply designs to HTML based websites. Because we are using Node.js, a JavaScript framework with support for structuring HTML, CSS can be applied to pages. There is no installation dependency for CSS. Instead, CSS files are present throughout our application directories or folders.

### Python
Python is a programming language used in our application in order to streamline the data migration process. As such, a number of Python scripts were developed in order to migrate user accounts and tool information. To run these scripts, Python must first be installed. To install Python, travel to the [Python Site](https://www.python.org/downloads/), choosing to install the latest release version (as of this tutorial, Python 3.12.3). Once downloaded, run through the installer wizard. After completing the installation wizard, Python will be ready to use.

### MySQL
MySQL is the programming language of choice used to create database tables, attributes, queries, and, is what's ultimately used to called to find database data. Installing MySQL will be needed in order to view our database tables when using the MySQL Workbench software. To begin with installation, travel to the [MySQL Community Server](https://dev.mysql.com/downloads/mysql/) page. Here, download the most recent version (as of the making of this tutorial 8.3.0) for your desired machine's operating system. After pressing download, press on "No thanks, just start my download" and wait for the install to be complete. Once installed, open the installer wizard to begin installing MySQL. Continue through the next few pages, pressing "Next", and agreeing to any terms of use. Make sure to choose "Typical" for the setup type. After the download is complete, begin going through the MySQL Configurator. This will allow you to configure your MySQL server instance. Click "Next" for the next few tabs until you reach the "Accounts and Roles" tab. You will need to make a root account password. This can be anything; however, it is vital to save this information. For this example, I will be using **password**. On the Windows Service page, deselect "Start the MySQL Server at System Startup". This will prevent MySQL Server from always running on your machine. In reality, you can just start and stop the service when needed. Continue to click through the remaining tabs and complete your MySQL Server install.

## Development Tools

### Visual Studio Code
Visual Studio Code is the main integrated development environment (IDE) platform our team used for development. By installing Visual Studio Code, accessing, viewing, understanding, and even modifying our code will become much simpler. To install Visual Studio Code, travel to Visual Studio Code's [downloads](https://code.visualstudio.com/download) page. Here, chose the correct operating system and begin the install. Once the download is complete, open the installer. Click "Next" through the installer windows, accepting any terms of use when necessary. Press the "Install" button and install Visual Studio Code. From here, you'll be able to open Visual Studio Code to access our teams files!

### MySQL Workbench
MySQL Workbench is a staple development used by the backend database team during application development. This tool allows developers to  efficiently construct MySQL database tables, queries, and diagrams. For the purposes of this application, if the initial database ever needed to be initialized, MySQL database could easily accomplish this. In order to install MySQL Workbench, travel to the [MySQL community downloads page](https://dev.mysql.com/downloads/workbench/). Once here, make sure the proper version of Workbench is chosen for you current system (As of the making of this wiki, the version is MySQL Workbench 8.0.36). Press the download button, on the next page press "No thanks, just start my download". Once the download is complete, open the wizard to begin installation. Proceed through the next few pages, pressing "Next" when applicable. Once the download is complete, you'll now be able use MySQL Workbench to view database data. 

> [!NOTE] 
> MySQL must be first installed before proceeding with the next steps. To install MySQL, refer to the [MySQL](https://github.com/Cookiesaurus/toolshed-app/wiki/Accessing-the-Development-Stack#mysql) section.

Once MySQL is installed, on your MySQL Workbench dashboard, you should be able to view your local instance for MySQL. It will look something like this:
<img width="884" alt="MySQL Workbench Dashboard" src="https://github.com/Cookiesaurus/toolshed-app/assets/55499700/4d7df7e9-14c5-4811-95e4-1598d72a631e">
Now, we will connect MySQL Workbench to our Lightsail database instance, holding all of the Tool Shed data. On the dashboard, next to "MySQL Connections", press the "+" button. This will pop up with the "Setup New Connection" window. We will need some Lightsail credentials in order to create this connection. These include the following:

> * Hostname: ls-9858058d0f47c2e4c292c2426c0260847de1aa38.c3i8ssyyouhq.us-east-2.rds.amazonaws.com
> * Username: dbmasteruser
> * Port: 3306
> * Password: ;p+Y<z15XBle|lw[1JXJPuy00Yg<knMj

The connection name should be named "SEAC-Tool-Shed-Database". These credentials must be inputted EXACTLY as they are shown above. The "Setup New Connection" window should look like the following: 

<img width="585" alt="Test MySQL Connection" src="https://github.com/Cookiesaurus/toolshed-app/assets/55499700/90628ba1-d6fc-46f7-9143-89a9297a73a9">

Once all credentials are entered, press "Close" and click on the new MySQL Connection on the dashboard. Enter the password and if done correctly, you 
will now be able to view the "SEAC_Tool_Shed" database on the Lightsail database instance. To see the database, click on "Schemas" and you will see the "SEAC_Tool_Shed" database! If any problems arise, make sure all of your credentials are correct, you have MySQL Server running on your machine, and the Lightsail database instance is running.

# Square Access
Square is the largest business technology platform serving all kinds of businesses. The Square operating system allows business owners to sell anywhere, work more efficiently, manage inventory, communicate with customers, book appointments, course meals, order online, and so much more. These tools unlock endless possibilities and countless opportunities for any operation from global chains to mom-and-pop shops. 
Square is being used in this project to integrate payments and subscriptions for The SEAC Tool Shed.
The necessary variables required to access Square's development toolkit are given below:
> * SQUARE_ACCESS_TOKEN='EAAAl2jsMOMh4IG_KPRzliYZ4o8k8UVICkdDL8CY6Y0A1ECAua0p4NdUd51Z1LhZ'
> * LOCATION_ID='LFETGS2GE8TGC'
> * SQUARE_APP_ID='sandbox-sq0idb-b3GBVpDWCRZfpKe13OsWQQ'

Once these variables are set in the local file, developers are able to access their Square Account to accept payments.
A brief tutorial to set it up is provided [here](https://developer.squareup.com/blog/accept-payments-with-square-using-next-js-app-router/).

To view income demographics, payment demographics, Subscription information, and other data, you need to do the following: 
* Sign In to [Square Developer Portal](https://squareup.com/login?app=developer&return_to=https://developer.squareup.com/apps).
> * Email Address : evanhiltzik00@gmail.com
> * Password : "'V2pZtg+Gk.*Zy
> * ! Double quotation mark is part of the password
* If the system prompts for a verification code, --ENTER HERE--
* Once signed in, navigate to [Square Developer Dashboard](https://developer.squareup.com/console/en/apps).
* In the left toolbar, click [Sandbox Test Accounts](https://developer.squareup.com/console/en/sandbox-test-accounts).
* Under sandbox test accounts, for the Default Test Account, click on the [Square Dashboard](https://squareupsandbox.com/dashboard/).
Here, on the left menu bar, you will find a variety of options to look at statistics regarding customers, subscriptions, payments, and invoices.

***
