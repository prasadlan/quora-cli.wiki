Code coverage helps you to assess what parts of your code hasn't been properly tested by your unit tests.

## Frontend
Angular Cli has an option of running code coverage and generating reports while running unit tests.
To generate code coverage report for your frontend code, run the following command:
```sh
ng test --code-coverage
```
You can see a new directory `/coverage` generated in your project directory. The coverage report can be found in this folder under the name `index.html`. Open this file in a web browser to find all the source code files and percentage code coverage for each of those files.

## Backend