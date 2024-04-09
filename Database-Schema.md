This page contains our MySQL database schema. Below is our E-R Diagram:
[e-r diagram]

## Table Listing
### Account Tables
* [Accounts](https://github.com/Cookiesaurus/toolshed-app/wiki/Database-Schema#accounts)
* [Current_Membership_Status](https://github.com/Cookiesaurus/toolshed-app/wiki/Database-Schema#current_membership_status)
* [Genders](https://github.com/Cookiesaurus/toolshed-app/wiki/Database-Schema#genders)
* [Gift_Cards](https://github.com/Cookiesaurus/toolshed-app/wiki/Database-Schema#gift_cards)
* [Membership_Levels](https://github.com/Cookiesaurus/toolshed-app/wiki/Database-Schema#membership_levels)
* [Privilege_Levels](https://github.com/Cookiesaurus/toolshed-app/wiki/Database-Schema#privilege_levels)
* [Waivers](https://github.com/Cookiesaurus/toolshed-app/wiki/Database-Schema#waivers)

### Transaction Tables
* [Transactions](https://github.com/Cookiesaurus/toolshed-app/wiki/Database-Schema#transactions)
* [Transaction_Types](https://github.com/Cookiesaurus/toolshed-app/wiki/Database-Schema#transaction_types)

### Tool Tables
* [Brands](https://github.com/Cookiesaurus/toolshed-app/wiki/Database-Schema#brands)
* [Categories](https://github.com/Cookiesaurus/toolshed-app/wiki/Database-Schema#categories)
* [Tool_Categories](https://github.com/Cookiesaurus/toolshed-app/wiki/Database-Schema#tool_categories)
* [Tool_Locations](https://github.com/Cookiesaurus/toolshed-app/wiki/Database-Schema#tool_locations)
* [Tool_Statuses](https://github.com/Cookiesaurus/toolshed-app/wiki/Database-Schema#tool_statuses)
* [Tool_Transactions](https://github.com/Cookiesaurus/toolshed-app/wiki/Database-Schema#tool_transactions)
* [Tool_Types](https://github.com/Cookiesaurus/toolshed-app/wiki/Database-Schema#tool_types)
* [Types](https://github.com/Cookiesaurus/toolshed-app/wiki/Database-Schema#types)
* [Tools](https://github.com/Cookiesaurus/toolshed-app/wiki/Database-Schema#tools)

***

## Accounts
The `Accounts` table contains individual account information. It connects to the ``, ``, and `` tables.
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

***

## Gift_Cards
The `Gift_Cards` table contains Gift Card data, such as the Membership Level of the gift card and an `Is_Applied` flag. It is connected to both the `Accounts` and the `Membership_Levels` tables.
| Field | Type | Purpose | Details |
| :---- | :--- | :------ | :------ | 
| Account_ID | INT | A **primary key** of the table; the unique ID of a gift card's assigned Account. | PRIMARY KEY NOT NULL UNIQUE |
| Card_Code | CHAR(6) | A **primary key** of the table; the randomly-generated activation code of the gift card. | PRIMARY KEY NOT NULL DEFAULT lpad(floor((rand() * 999999.99)),6,_utf8mb4'0')| Membership_Level | TINYINT | The level of the membership associated with the gift card. | NOT NULL UNIQUE |
| Is_Applied | TINYINT(1) | A flag indicating whether a gift card has been redeemed. | NOT NULL DEFAULT '0' |

***

## Membership_Levels
The `Membership_Levels` table contains membership levels, such as `Builder` and `Inactive`. It is connected to both the `Accounts` and `Gift_Cards` tables.
| Field | Type | Purpose | Details |
| :---- | :--- | :------ | :------ | 
| Membership_Level | TINYINT | The **primary key** of the table; connects with the `Accounts` table. | PRIMARY KEY NOT NULL UNSIGNED AUTO_INCREMENT |
| Membership_Title | VARCHAR(255) | The name of the membership level, such as `Tinker`. | NOT NULL |
| Membership_Price | FLOAT | The annual purchase price of the membership. | NOT NULL |
| Max_Tool_Checkout | INT | The maximum number of tools that can be checked out under the membership level. | NOT NULL UNSIGNED |
| Is_Organizational | TINYINT(1) | A flag indicating whether a membership level is organizational, and therefore invisible to non-organization Accounts. | NOT NULL |

***

## Privilege_Levels
The `Privilege_Levels` table contains the privilege levels accounts can have, such as `Manager` and `Admin`. It is connected to the `Accounts` table.
| Field | Type | Purpose | Details |
| :---- | :--- | :------ | :------ | 
| Privilege_Level | TINYINT | The **primary key** of the table; connects with the `Accounts` table. | PRIMARY KEY NOT NULL UNSIGNED |
| Privilege_Title | VARCHAR(255) | The name of the privilege level, such as `Customer`. | NOT NULL |

***

## Tool_Categories
The `Tool_Categories` table contains tool categories, such as `Crafting` and `Masonry`. It is connected to both the `Categories` and the `Tools` tables.
| Field | Type | Purpose | Details |
| :---- | :--- | :------ | :------ | 
| Tool_ID | INT | A **primary key** of the table; connects from the `Tools` table as a **foreign key**. | PRIMARY KEY NOT NULL UNSIGNED |
| Category_ID | INT | A **primary key** of the table; connects from the `Categories` table as a **foreign key**. | PRIMARY KEY NOT NULL UNSIGNED |

***

## Tool_Locations
The `Tool_Locations` table contains tool locations, such as `Mobile Unit - Thomas P. Ryan Center (Monday)` and `Main Location`. It is connected to the `Tools` table.
| Field | Type | Purpose | Details |
| :---- | :--- | :------ | :------ | 
| Tool_Location | INT | The **primary key** of the table; connects from the `Tools` table to check on `Current_Location` and `Home_Location`. | PRIMARY KEY NOT NULL UNSIGNED AUTO_INCREMENT |
| Location_Name | VARCHAR(255) | The name of the location. | NOT NULL |

***

## Tool_Statuses
The `Tool_Statuses` table contains tool statuses, such as `Mobile Unit - Thomas P. Ryan Center (Monday)` and `Main Location`. It is connected to the `Tools` table.
| Field | Type | Purpose | Details |
| :---- | :--- | :------ | :------ | 
| Tool_Status | TINYINT | The **primary key** of the table; connects from the `Tools` table to check on `Current_Location` and `Home_Location`. | PRIMARY KEY NOT NULL UNSIGNED |
| Location_Name | VARCHAR(255) | A **primary key** of the table; connects from the `Categories` table as a **foreign key**. | NOT NULL |