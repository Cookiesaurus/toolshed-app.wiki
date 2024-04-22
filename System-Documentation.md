The system documentation page contains a plethora of information regarding various elements of the application system from database structure and data migration to the project directory structure and user interfaces. Please refer to the corresponding section below when questions appear relating to the application system.

## Privileges, User Levels, and Access Levels

## Database Schema Information

Please refer to the [Database Schema Information](https://github.com/Cookiesaurus/toolshed-app/wiki/Database-Schema-Information) page for more information regarding database design.

## Application User Interfaces

## Application Directory Structure

## Data Migration
1. Open up terminal window and install SquareUp
There are 2 methods
> 1. pip install squareup

> OR
> 1. git clone https://github.com/square/square-python-sdk.git
> 2. cd square-python-sdk
> 3. python3 -m pip install .
2. Set SQUARE_ACCESS_TOKEN
> WINDOWS
> * set SQUARE_ACCESS_TOKEN="EAAAl2jsMOMh4IG_KPRzliYZ4o8k8UVICkdDL8CY6Y0A1ECAua0p4NdUd51Z1LhZ"<br>
MAC
> * export SQUARE_ACCESS_TOKEN="EAAAl2jsMOMh4IG_KPRzliYZ4o8k8UVICkdDL8CY6Y0A1ECAua0p4NdUd51Z1LhZ"
3. Change the terminal directory to the toolshed-app folder
4. Run the python script
> Write the following code
> "python3 ./Database/datamigration.py"
