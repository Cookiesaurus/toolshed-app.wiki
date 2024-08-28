The deployment procedure will walk you though how to initially deploy and get the application up and running. This guide will consist of multiple steps, each with specific instructions and links to other parts of the wiki. Our [Deployment Plan Document](https://docs.google.com/document/d/1TdqzHwgsFTGVGSGPu51VgUwy3dAxEgkD4XvBv2wpGaU/edit?usp=sharing) has more details on initial setup and configuration. 

> [!NOTE]
> From testing, we are able to access the app on Lightsail given that we SSH into the instance. This can be easily done on the Lightsail instance page; more information can be found [here](https://github.com/Cookiesaurus/toolshed-app/wiki/Accessing-the-Development-Stack#lightsail-nodejs-instance). Once in the SSH terminal, change directories to toolshed-app using `cd toolshed-app` From here run `npm run dev`. Once complied, you will be able to access the app at [http://52.60.91.143:3000/](http://52.60.91.143:3000/). Please make sure to keep the SSH terminal open!

# Deployment Instructions
## Step 0: Download Dependencies

In order to ensure this process runs smoothly, a number of instructions regarding access to the development stack has been created. Please refer to each area in the (Accessing the Development Stack)[https://github.com/Cookiesaurus/toolshed-app/wiki/Accessing-the-Development-Stack] page before continuing with the deployment.

## Step 1: Downloading Application Files to Localhost

Application development has relied on Git, a version control system to track, manage, and save our code throughout development. By traveling to the Handymen [Github](https://github.com/Cookiesaurus/toolshed-app) page, you will find our entire project repository. By pressing the "Code" button, followed by "Download Zip", our entire project repository will be downloaded to your local machine. Unzip this file to a location on your local machine before proceeding. 

## Step 2: Downloading Application Files to the Lightsail Node.js Instance

Before we can use our Lightsail instances, me must first set these instances up with the proper files needed. For our Node.js instance, we need to upload our repo files to the instance. In order to do this we need to first create a SSH key on the Node.js Lightsail instance. After the key is created you need to add the contents of the id_rsa.pub file to the keys linked to your GitHub account. After that you will be able to run the ***git clone <GitHub repo link>*** command. For a better video tutorial on how to do this watch this video [here](https://www.youtube.com/watch?v=icfevBYas9s)

## Step 3: Creating .env.local file

On both the localhost and Node.js machines, a .env.local file must be created. This file contains a number of important environment variables that are called throughout the application. The contents of this file must match the following:

> * DB_HOSTNAME=ls-9858058d0f47c2e4c292c2426c0260847de1aa38.c3i8ssyyouhq.us-east-2.rds.amazonaws.com
> * DB='SEAC_Tool_Shed'
> * DB_USER='dbmasteruser'
> * DB_PORT=3306
> * DB_PASSWORD=';p+Y<z15XBle|lw[1JXJPuy00Yg<knMj'
> * SECRET_KEY='M//6sk/jxMJFC6UR0I7F8vKHYTHjqsKdwi5+N02O5Ac='
> * SQUARE_ACCESS_TOKEN='EAAAl2jsMOMh4IG_KPRzliYZ4o8k8UVICkdDL8CY6Y0A1ECAua0p4NdUd51Z1LhZ'
> * LOCATION_ID='LFETGS2GE8TGC'
> * SUBSCRIPTION_PLAN_ID='PNOLD2MJSL7EHXBJIEVIB4LB'
> * SQUARE_APP_ID='sandbox-sq0idb-b3GBVpDWCRZfpKe13OsWQQ'


## Step 4: Running Initial Database File

Once the environment variables have been set, we can run our initial database script. Within the folder named `Database`, there is a file named `SEAC_Tool_Shed.sql`. This file once run, will establish our initial database on our Lightsail instance. In order to run this database file, MySQL Workbench must be installed. Instructions for installing this can be found [here](https://github.com/Cookiesaurus/toolshed-app/wiki/Accessing-the-Development-Stack#mysql-workbench). Once this is installed, make sure you follow the instructions to establish a connection to the running Lightsail database. In MySQL Workbench, you can click the newly created connection to allow you to run the database script. You can either open this file in MySQL Workbench or you can copy its contents over. Nonetheless, once the files contents are in MySQL Workbench, you can press the yellow lightning bolt to source the script. Once sourced, the database will be loaded onto the Lightsail database.


## Step 5: Running Data Migration Scripts

Once the .env.local file is created, we not only will our project application compile correctly, but will be able to run our data migration script. In order to run these scripts, some basic instruction has been provided in the [Data Migration](https://github.com/Cookiesaurus/toolshed-app/wiki/System-Documentation#data-migration) tab. Additionally, if this is the first time using Pythons, some dependencies may need to be installed in order to run the script with no errors. In a terminal window, run the following command `pip install <package-name>` with the `<package-name>` being all of the following:

> * pymysql
> * requests
> * base64
> * numbers
> * datetime
> * re
> * Client
> * os

The `pip install <package-name>` will need to be run for each of the above packages. Using a Visual Studio Code (refer to Step 0) terminal will make running this script much easier of a process. The file is called `datamigration.py` in the `Database` folder. Run `python3 datamigration.py to run the file.  Ensure no errors are populated in the terminal. If no errors appear, then the scripts have run and data has been populated! 

## Step 6: Connect to the Application
Assuming the above instructions have been completed, traveling to [https://52.60.91.143:3000/](https://52.60.91.143:3000/) will connect you to the Lightsail instance. At this point, the application is fully up, running, and usable!

# Localhost Fallback
During final development, our team has run into a number of Lightsail related issues when it comes to keeping our Node.js application running. On our end, the app keeps shutting off unexpectedly. As such, if needed, instructions will be in place below describing how to run the application on your local machine.

## Step 0: Download Dependencies

In order to ensure this process runs smoothly, a number of instructions regarding access to the development stack has been created. Please refer to each area in the (Accessing the Development Stack)[https://github.com/Cookiesaurus/toolshed-app/wiki/Accessing-the-Development-Stack] page before continuing with the deployment.

## Step 1: Downloading Application Files to Localhost

Application development has relied on Git, a version control system to track, manage, and save our code throughout development. By traveling to the Handymen [Github](https://github.com/Cookiesaurus/toolshed-app) page, you will find our entire project repository. By pressing the "Code" button, followed by "Download Zip", our entire project repository will be downloaded to your local machine. Unzip this file to a location on your local machine before proceeding. For the next steps, make sure you open the newly downloaded files to begin setting up the environment.

## Step 2: Creating .env.local file

On both the localhost and Node.js machines, a .env.local file must be created. This file contains a number of important environment variables that are called throughout the application. The contents of this file must match the following:

> * DB_HOSTNAME='localhost'
> * DB='SEAC_Tool_Shed'
> * DB_USER=root
> * DB_PORT=3306
> * [**DB_PASSWORD='########'**]
> * SECRET_KEY='M//6sk/jxMJFC6UR0I7F8vKHYTHjqsKdwi5+N02O5Ac='
> * SQUARE_ACCESS_TOKEN='EAAAl2jsMOMh4IG_KPRzliYZ4o8k8UVICkdDL8CY6Y0A1ECAua0p4NdUd51Z1LhZ'
> * LOCATION_ID='LFETGS2GE8TGC'
> * SUBSCRIPTION_PLAN_ID='PNOLD2MJSL7EHXBJIEVIB4LB'
> * SQUARE_APP_ID='sandbox-sq0idb-b3GBVpDWCRZfpKe13OsWQQ'

The DB_PASSWORD variable will need to be set to whatever the password is for your root user on your local system!

## Step 3: Running Initial Database File

Once the environment variables have been set, we can run our initial database script. Within the folder named `Database`, there is a file named `SEAC_Tool_Shed.sql`. This file once run, will establish our initial database on our localhost. In order to run this database file, MySQL Workbench must be installed. Instructions for installing this can be found [here](https://github.com/Cookiesaurus/toolshed-app/wiki/Accessing-the-Development-Stack#mysql-workbench). Once this is installed, make sure you choose to connect to the locally running MySQL server. In MySQL Workbench, you can click the newly created connection to allow you to run the database script. You can either open this file in MySQL Workbench or you can copy its contents over. Nonetheless, once the files contents are in MySQL Workbench, you can press the yellow lightning bolt to source the script. Once sourced, the database will be loaded.

## Step 4: Running Data Migration Scripts

Once the .env.local file is created, we not only will our project application compile correctly, but will be able to run our data migration script. In order to run these scripts, some basic instruction has been provided in the [Data Migration](https://github.com/Cookiesaurus/toolshed-app/wiki/System-Documentation#data-migration) tab. Additionally, if this is the first time using Pythons, some dependencies may need to be installed in order to run the script with no errors. In a terminal window, run the following command `pip install <package-name>` with the `<package-name>` being all of the following:

> * pymysql
> * requests
> * base64
> * numbers
> * datetime
> * re
> * Client
> * os

The `pip install <package-name>` will need to be run for each of the above packages. Using a Visual Studio Code (refer to Step 0) terminal will make running this script much easier of a process. The file is called `datamigration.py` in the `Database` folder. Before running this file, lines 12 to 16 in the file will need to be changed to reflect the localhost environment. You will need to change: 

> * host: 'localhost'
> * user: 'root'
> * password: <WHATEVER YOUR ROOT USER PASSWORD IS'

Once this is changed, type`python3 datamigration.py` in the terminal to run the file.  Ensure no errors are populated in the terminal. If no errors appear, then the scripts have run and data has been populated! 

## Step 6: Connect to the Application
Assuming the above instructions have been completed, we must now start our application. In a Visual Studio Code terminal type the following to update npm: `npm i`. After this is updated, type `npm run dev` to start the application. Once the app is started, travel to [https://localhost:3000](https://localhost:3000) view the application.
