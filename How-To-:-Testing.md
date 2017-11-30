## Frontend Testing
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
This opens a window in the browser with a list of all unit tests and their success/failure statuses.

## Backend Testing
[Mocha](https://mochajs.org/) is used for back end testing.
Install mocha globally
```sh
npm install --global mocha
```
or as a development dependency for your project
```sh
npm install --save-dev mocha
```
To run the tests:
```sh
npm test
```

## End-To-End Testing (e2e testing)
[Protractor](http://www.protractortest.org/#/) is used for end to end testing.
Install Protractor using the following command:
```sh
npm install -g protractor
```
To run the tests:
```sh
node e2e
```
The end-to-end tests run pretty quick and it can be hard for you to watch what is happening exactly. This piece of code snippet helps the tests to slow down so that it's easy for you to observe.
```sh
var origFn = browser.driver.controlFlow().execute;

browser.driver.controlFlow().execute = function() {
  var args = arguments;

  // queue 75ms wait
  origFn.call(browser.driver.controlFlow(), function() {
    return protractor.promise.delayed(75);
  });

  return origFn.apply(browser.driver.controlFlow(), args);
};
```
Make sure the above code is executed before any of the tests are invoked.