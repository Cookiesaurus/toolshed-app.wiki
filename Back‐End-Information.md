### Back-End Structure
The `app` directory contains virtually all code related to the application's back-end functionality within its directories and files. `globals.css`, `layout.js`, `lib.js`, and `page.js` contain global components and styles for the entire application.

Sub-directories of `app`, such as `giftcard`, are (or contain) individual web-pages of this application. Webpage sub-directories will generally have their own stylesheet (`giftcard.css`), as well as `layout.js` and `page.js` for functionality and display. 

Some sub-directories of `app` have their own sub-directories, like `account`, 

Listed below are the sub-directories of `app`.
* **Account** (`app/account`): The account page and its sub-pages, `app/account/profile` and `app/account/rentals`.
* **Admin** (`app/admin`): The admin main page and dashboard, `app/admin/dashboard`.
* ****