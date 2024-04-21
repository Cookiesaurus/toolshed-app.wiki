## Top Level Files

Top-level files are used to configure our application, manage dependencies, run middleware, and define environment variables. These files include:

- `next.config.js`: Configuration file for Next.js
- `package.json`: Project dependencies and scripts
- `middleware.js`: Next.js request middleware
- `.env.local`: Local environment variables
- `.gitignore`: Git files and folders to ignore
- `jsconfig.json`: Configuration file for JavaScript

## Top Level Folders

Top-level folders are used to organize our code base and separate the different functionalities necessary for our application. These folders include:

- `actions`: This houses all of the server action functions that can be used in Server and Client Components to handle form submissions and data mutations in our application.
- `app`: This houses all of the routes that will be specific to our web application. Each subdirectory within this folder is a route that is accessible to users.
- `components`: This houses all of our user interface components that are used within our application. Each subdirectory specifies the component that is being created for the user within the application.
- `Database`: This houses all of the database-specific files needed for our application.
