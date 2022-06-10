
## How to run

### Running API server locally

```bash
npm run dev
```

You will know the server is running by checking the output of the command `npm run dev`

```bash
DataBase connected successfully...
🚀App is running ... 

Press CTRL + C to stop the process.
```

**Note:** Update your MongoDB connection string in `.env` file.

### **Creating new controllers**

If you need to add more controllers to the project just create a new file in `/src/controllers/` and use them in the routes.


### **Creating new models**

If you need to add more models to the project just create a new file in `/src/models/` and use them in the controllers.


### **Creating new routes**

If you need to add more routes to the project there are three types of routes:
1. private route
    - The route that requires authentication

    **Note:** we have created auth middleware for checking the user token `Bearer token` require.

2. public route
    - the route that accesses publicly


3. auth route
    - route related to authentication ( for example login, register, forgot password, etc )

**Notes**: If you need to add more routes to the project just create a new file in `src/routes/` and add it in `/routes/api.js` it will be loaded dynamically.

## Tests

### Running Test Cases

```bash
npm test
```

You can set a custom command for a test at the `package.json` file inside the `scripts` property. You can also change timeout for each assertion with `--timeout` parameter of mocha command.

### Creating new tests

If you need to add more test cases to the project just create a new file in `/test/` and run the command.

## ESLint

### Running Eslint

```bash
npm run lint
```

You can set custom rules for eslint in the `.eslintrc.json` file, Added at the project root.