## Back-End Structure
The structure of the project directory is as follows:
<details>
<summary><strong>Show/Hide Project Directory</strong></summary>

```
│root
│
├── actions
│   ├── actions.js
│   ├── addNewUser.js
│   ├── adminActions.js
│   └── squareActions.js
├── app
│   ├── account
│   │   ├── giftcard
│   │   │   └── page.js
│   │   ├── membership
│   │   │   └── page.js
│   │   ├── profile
│   │   │   └── page.js
│   │   ├── saved-cards
│   │   │   └── page.js
│   │   ├── security
|   |   │   ├── error.js
│   │   │   └── page.js
│   │   ├── transaction-history
│   │   │   └── page.js
│   │   └── layout.js
│   ├── addcard
│   │   ├── layout.js
│   │   └── page.js
│   ├── admin
│   │   ├── customers
|   |   │   ├── createuser
|   |   │   │   ├── error.js
|   |   |   │   └── page.js
|   |   │   ├── edit
|   |   |   │   └── page.js
|   |   │   ├── loan
|   |   │   │   ├── details
|   |   |   |   │   └── page.js
|   |   |   │   └── page.js
|   |   │   ├── transactions
|   |   |   │   └── page.js
│   │   │   └── page.js
│   │   ├── dashboard
|   |   │   ├── layout.js
│   │   │   └── page.js
|   |   ├── inventory
|   |   │   ├── checkin
|   |   |   │   └── page.js
|   |   │   ├── checkout
|   |   |   │   └── page.js
|   |   │   ├── edit
|   |   |   │   └── page.js
|   |   │   ├── new_item
|   |   |   │   └── page.js
│   │   │   └── page.js
│   │   ├── reports
|   |   │   ├── custom
|   |   |   │   └── page.js
|   |   │   ├── items
|   |   |   │   └── page.js
|   |   │   ├── loans
|   |   |   │   └── page.js
|   |   │   ├── maintenance
|   |   |   │   └── page.js
|   |   │   ├── membership
|   |   |   │   └── page.js
|   |   │   ├── revenue
|   |   |   │   └── page.js
│   │   │   └── layout.js
|   |   ├── dashboard.css
│   │   └── layout.js
│   ├── api
│   ├── config
│   ├── cronjob
│   ├── css
│   ├── giftcard
│   ├── inventory
│   ├── login
│   ├── logout
│   ├── payment
│   ├── public
│   ├── sign-up
│   ├── subscription
│   ├── globals.css
│   ├── layout.js
│   ├── lib.js
│   ├── not-found.js
│   └── page.js
├── components
│   ├── css
│   │   ├── **/*.css
│   ├── images
│   ├── js
│   └── index.html
├── Database
│   ├── accountmigration.py
│   ├── datamigration.py
│   ├── Needed_Queries.sql
│   ├── SEAC Tool Shed with Customer column.sql
│   ├── SEAC_Tool_Shed_Database_Schema.mwb
│   └── SEAC_Tool_Shed.sql
├── lib
│   ├── actions
│   │   └── formHandler.js
│   └── index.html
├── node_modules
│   └── ...
├── .eslintrc.json
├── .gitignore
├── Accounts_ToolShed.xls
├── Accounts_ToolShed.xlsx
├── env.download
├── Gate_Review_2_Tools.xlsx
├── jsconfig.json
├── middleware.js
├── next.config.js
├── package.json
├── README.md
├── SEAC_Tool_Shed_Inventory.xls
└── the-tool-shed-logo-transparent-bg.png
```

</details>

## `/app`

The `app` directory contains virtually all code related to the application's back-end functionality within its directories and files. `globals.css`, `layout.js`, `lib.js`, `not-found.js`, and `page.js` contain global components and styles for the entire application.

Sub-directories of `app`, such as `giftcard`, are (or contain) individual web-pages of this application. Webpage sub-directories will generally have a `layout.js` and `page.js` for display and functionality, respectively. 

Some sub-directories of `app` have their own sub-directories, like `account` and `inventory`. These sub-directories only contain `page.js` and inherit a parental `layout.js`.

<br/>

## `/components`

The `components` directory contains user interface components, such as `Footer.js` and `AdminSideBar.js`.

Sub-directories of `components`, such as `FormComponents` and `PopularTools`, have one or more component files in them, such as `FormComponents/newUserSchema.js` and `PopularTools/PopularTools.js`. `components/admin` has its own sub-directories to store groups of component files, such as `admin/reports/RevenueReport.js` and `admin/tools/AdminInventory.js`.

`BreadCrumb.js` contains the ["breadcrumb"](https://component.gallery/components/breadcrumbs/) interface component indicating the path and depth of the current page.

<br/>

## Additional Information

<br/>