This page contains our MySQL database schema. Below is our E-R Diagram:
[e-r diagram]

## Table Listing
### User Tables
* Accounts
* Current_Membership_Status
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

## Accounts
The `accounts` table contains individual account information.
| Field | Type | Purpose | Details |
| :---- | :--: | :------ | ------: | 
| Account_ID | INT | The primary key of the table. Auto-increments. | NOT NULL |
| Customer_ID | VARCHAR(40) | ;;; |
| First_Name | VARCHAR(255) | The Account's first name. | |
| Last_Name | VARCHAR(255) | The Account's last name. |
| DOB | DATE | The Account's birth date. |
| Gender_Code | TINYINT | A **foreign key** which connects to the `Genders` table. |
| Organization_Name | VARCHAR(255) | The Account's Organization Name. |