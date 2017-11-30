# Installation

## Front End (Angular)

This project was generated with [Angular CLI](https://github.com/angular/angular-cli) version 1.3.2.

### 1. Development server

Run `ng serve` for a dev server. Navigate to `http://localhost:4200/`. The app will automatically reload if you change any of the source files.

### 2. Code scaffolding

Run `ng generate component component-name` to generate a new component. You can also use `ng generate directive|pipe|service|class|guard|interface|enum|module`.

### 3. Build

Run `ng build` to build the project. The build artifacts will be stored in the `dist/` directory. Use the `-prod` flag for a production build.

### 4. Further help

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
Once the the installation is done, please clone the repository and inside the root directory of the application run the following.

```sh
node app.js
```
