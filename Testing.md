One of the important task which most of the developers ignores is writing unit tests for the code. Unit test is not just a help to tester or quality assurance team but its the proof of quality of the code.

First install the testing frameworks we’ll use as dev-dependencies, meaning they won’t get installed when we run npm install in a production environment, but we still need them during development in order to do our work. 
Run the following commands to set up the test framework:

`npm install --save-dev mocha supertest should`

### Modules used for testing environment

[Mocha](http://visionmedia.github.io/mocha/)(http://visionmedia.github.io/mocha/) 

[Supertest](https://github.com/visionmedia/supertest) for HTTP assertions

[Should.js](https://github.com/visionmedia/should.js) for BDD style tests .

### Terminology

Mocha supports more traditional TDD interfaces:

    suite: analogous to describe
    test: analogous to it
    setup: analogous to before
    teardown: analogous to after
    suiteSetup: analogous to beforeEach
    suiteTeardown: analogous to afterEach

Test cases (describe) can be nested inside other test cases. Nesting of describe constructions is a good idea in large test files. 

You need to provide description of unit test using “describe” function and use “it” to define several unit test cases into it. “it” provides us “done” function is used to indicate the end of test case.

### How to run tests

first go to project folder
then type:

`node_modules\.bin\mocha -u exports test\api-test\*` or `npm test`