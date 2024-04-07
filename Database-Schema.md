This page contains our MySQL database schema. Below is our E-R Diagram:
[e-r diagram]

## Table Listing
### Account Tables
* [Accounts](https://github.com/Cookiesaurus/toolshed-app/wiki/Database-Schema#accounts)
* [Current_Membership_Status](https://github.com/Cookiesaurus/toolshed-app/wiki/Database-Schema#current_membership_status)
* Genders
* Gift_Cards
* Membership_Levels
* Privilege_Levels
* Waivers

### Transaction Tables
* Transactions
* Transaction_Types

### Tool Tables
* Brands
* Categories
* Tool_Categories
* Tool_Locations
* Tool_Statuses
* Tool_Transactions
* Tool_Types
* Types
* Tools


***


## Accounts
The `Accounts` table contains individual account information.
| Field | Type | Purpose | Details |
| :---- | :--- | :------ | :------ | 
| Account_ID | INT | The **primary key** of the table. | NOT NULL AUTO_INCREMENT |
| Customer_ID | VARCHAR(40) | ;;; | Default NULL |
| First_Name | VARCHAR(255) | The Account's first name. | NOT NULL |
| Last_Name | VARCHAR(255) | The Account's last name. | NOT NULL |
| DOB | DATE | The Account's birth date. | NOT NULL |
| Gender_Code | TINYINT | A **foreign key** which connects to the `Genders` table. | NOT NULL UNIQUE |
| Organization_Name | VARCHAR(255) | The Account's optional Organization Name. | Default NULL |

## Current_Membership_Status
The `Current_Membership_Status` table contains membership statuses, such as ;;;;;;;.
| Field | Type | Purpose | Details |
| :---- | :--- | :------ | :------ | 
| Membership_Status | TINYINT | The **primary key** of the table; connects to the `Accounts` table. | NOT NULL UNIQUE |
| Membership_Status_Description | VARCHAR(255) | An optional description of a Membership Status. | Default NULL |