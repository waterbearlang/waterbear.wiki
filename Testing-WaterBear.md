## Why

Why do we test?

We test so we can find bugs before they are released in to production.
It tells us if what we intended to happen, actually happens. For a project that tries to tackle as much as WaterBear does it is important that the developers get the code base right. If we do not we may be teaching viewers how to code badly or turn them away from programming, which is the opposite of what we want. There are many more reasons for testing, but this is a short version. Happy Testing!

## Installation
In order to test Waterbear one must first install [node](http://nodejs.org) and then install all of the dependencies
with node:

`npm install`

once all of the dev dependency packages are installed you should continue to the next section.

## Mocha
WaterBear uses [mocha](http://visionmedia.github.io/mocha/) as a testing framework.
Mocha is simple and easy to use. Mocha is a javascript test framework that can be used for synchronous and asynchronous testing. All mocha test cases are run serially and in conjunction with Mocha we use assertion libraries like [chai](http://chaijs.com) and [sinon for stubs and spies](http://sinonjs.org).

A small mocha test file example with chai assertion library would be:
```
describe("File Test Suite", function(){
   it("Create File", function(){
        // some code to attempt and test file creation
        assert.isNotNull(file, 'file should not be null');
   });
   it("Delete File", function() {
        // some code to attempt test file deletion.
        assert.isNull(file, 'error message');
   });
});
```
## Karma
[karma](http://karma-runner.github.io/) is the test runner that is used for Waterbear. Karma allows a developer to run multiple instances of mocha files across multiple browsers allowing us to test Waterbear across all major browsers. This way you can find bugs that only work on certain platforms. Mobile devices can even connect to an instance of karma by loading accessing the same IP address and port number that the Karma server is using.

Karma is the program that will load all files that you want to test using the _karma.conf.js_ It is in the karma.conf.js that all the parameters of testing is defined. It will load the frameworks like mocha, chai, and sinon, it will define how to report the test results, level of logging, the port number the server will use, the browsers to load, and which files to watch changes for. Whenever a watched file is changed (and the feature is not disabled) the tests will be run again.
More information on karma.conf.js can be found [here](http://karma-runner.github.io/0.12/config/configuration-file.html).
## How to Create a Test File

## How to Run Tests
Running the tests are easy.
You must call karma with the config file

`karma karma.conf.js`

or you can use 

`make test`

which should work too.

###Small Tips

* If you find that *_runtime.js depends on a value generated at runtime, from the window object, another file
 create stubs for that needed value. 
* Only load browsers that you can use
* You can run the mocha tests without using Karma with mocha testfile.js