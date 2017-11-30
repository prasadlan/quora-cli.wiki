## Front End (Angular)

This project was generated with [Angular CLI](https://github.com/angular/angular-cli) version 1.3.2.

### 1. Set up Development Environment
#### 1.1 Install Node.js and npm if they are not already installed on your machine.
Verify that you are running at least node 6.9.x and npm 3.x.x by running `node -v` and `npm -v` in a terminal/console window. Older versions produce errors, but newer versions are fine.

#### 1.2 Install [Angular Cli](https://github.com/angular/angular-cli) globally.
```sh
npm install -g @angular/cli
```

### 2. Create a new project
#### 2.1 Create from scratch
Generate a new project and skeleton application by running the following commands:
```sh
ng new quora
```
#### 2.2 Clone the repository and continue with the next steps.
```sh
git clone REPOSITORY_CLONE_URL
```

### 3. Serve the application
Go to project directory and launch the server.
```sh
cd my-app
ng serve --open
```

The ng serve command launches the server, watches your files, and rebuilds the app as you make changes to those files.
Using the --open (or just -o) option will automatically open your browser on http://localhost:4200/.

### 4. Build
Run `ng build` to build the project. The build artifacts will be stored in the `dist/` directory. Use the `-prod` flag for a production build.

### 5. Code Scaffolding
Run `ng generate component component-name` to generate a new component. You can also use `ng generate directive|pipe|service|class|guard|interface|enum|module`.

### 6. Further help

To get more help on the Angular CLI use `ng help` or go check out the [Angular CLI README](https://github.com/angular/angular-cli/blob/master/README.md)

## Back End (Node.js)

### 1. Requirements
- node.js version v6.11.3
- express.js
- mocha
- supertest
- mongoDB (Database)

### 2. Installation
#### 2.1 Nodejs v6.11.3 installation
```sh
curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
sudo apt-get install -y nodejs
```
#### 2.2 MongoDB installation
Follow steps in the given link to install mongodb.
https://docs.mongodb.com/v3.0/tutorial/install-mongodb-on-ubuntu/

#### 2.3 Testing frameworks
Run the below commands to install the testing frameworks.
```sh
npm install --save-dev supertest
npm install --save-dev mocha
npm install chai
```
#### 2.4 Expressjs and other frameworks
```sh
npm install express --no-save
npm install mongoose
npm install bcryptjs
npm install elasticsearch
npm install jsonwebtoken
```
### 3. Running application
Once installation is complete, clone the repository and inside the root directory of the application run the following command:

```sh
node app.js
```
The server will running at : http://localhost:3000/