This page contains our MySQL database schema. Below is our E-R Diagram:
[e-r diagram]

## Table Listing
### Account Tables
* [Accounts](https://github.com/Cookiesaurus/toolshed-app/wiki/Database-Schema#accounts)
* [Current_Membership_Status](https://github.com/Cookiesaurus/toolshed-app/wiki/Database-Schema#current_membership_status)
* [Genders](https://github.com/Cookiesaurus/toolshed-app/wiki/Database-Schema#genders)
* Gift_Cards
* Membership_Levels
* Privilege_Levels
* Waivers

### Transaction Tables
* Transactions
* Transaction_Types

### Tool Tables
* [Brands](https://github.com/Cookiesaurus/toolshed-app/wiki/Database-Schema#brands)
* [Categories](https://github.com/Cookiesaurus/toolshed-app/wiki/Database-Schema#categories)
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

***

## Brands
The `Brands` table contains tool brands, such as `Makita` or `DeWalt`.
| Field | Type | Purpose | Details |
| :---- | :--- | :------ | :------ | 
| Brand_Name | VARCHAR(255) | The **primary key** of the table; connects to the `Tools` table. | NOT NULL

***

## Categories
The `Categories` table contains tool categories, such as `Carpentry` or `Roofing`.
| Field | Type | Purpose | Details |
| :---- | :--- | :------ | :------ | 
| Category_ID | INT | The **primary key** of the table; connects to the `Tools` table. | NOT NULL UNIQUE AUTO_INCREMENT |
| Category_Name | VARCHAR(255) | The name of the category. | NOT NULL |

***

## Current_Membership_Status
The `Current_Membership_Status` table contains membership statuses, such as ;;;;;;;.
| Field | Type | Purpose | Details |
| :---- | :--- | :------ | :------ | 
| Membership_Status | TINYINT | The **primary key** of the table; connects to the `Accounts` table. | NOT NULL UNIQUE |
| Membership_Status_Description | VARCHAR(255) | An optional description of a Membership Status. | Default NULL |

***

## Genders
The `Genders` table contains genders, such as `Female` and `Non-Binary`.
| Field | Type | Purpose | Details |
| :---- | :--- | :------ | :------ | 
| Gender_Code | TINYINT | The **primary key** of the table; connects to the `Accounts` table. | NOT NULL UNIQUE AUTO_INCREMENT |
| Gender_Name | VARCHAR(255) | The name of the gender. | NOT NULL |