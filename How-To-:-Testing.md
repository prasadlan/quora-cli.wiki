## Front End Testing
[Karma](http://karma-runner.github.io/0.13/index.html) is used for front end unit testing. 
If not already installed when installing npm packages, it can installed separately by using the following command:
```sh
npm install karma
```
To run the unit tests:
```sh
ng test
```
This command compiles the application into an output directory. Tests are executed after a build is executed via Karma. All files are then automatically watched for changes. You can run tests only once by using:
```sh
ng test --watch=false
```
## Back End Testing

## End-To-End Testing (e2e testing)
[Protractor](http://www.protractortest.org/#/) is used for back end testing.
Install Protractor using the following command:
```sh
npm install -g protractor
```
To run the tests:
```sh
node e2e
```