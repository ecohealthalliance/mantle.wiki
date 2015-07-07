# Unit Tests

Our unit tests are package-level and are written with [Munit](https://github.com/practicalmeteor/meteor-munit), which is a wrapper around TinyTest.

You can run unit tests for a package and display the results in the browser using

`    meteor test-packages packages/NAME_OF_PACKAGE`


Alternatively, you can use [spacejam](http://practicalmeteor.com/testing-meteor-packages-command-line-travis-ci/) to run the unit tests in the console using the command

`    spacejam test-packages packages/NAME_OF_PACKAGE`


# End-to-end tests
Our end-to-end tests are app-level and are written with [Cucumber](https://github.com/xolvio/meteor-cucumber). You can run a single spec by putting the tag "@dev" just above the spec's scenario definition, then starting your meteor server.  The result of the spec will show up in the Velocity window.

Add the following line to your environment (e.g., add it to ~/.bash_profile) to prevent Velocity from saving a screenshot every time a test fails:

`    export CHIMP_OPTIONS="--tags=@dev --browser=chrome --no-screenshotsOnError"`

You can run all tests by running

`VELOCITY_CI=1 CHIMP_OPTIONS="" meteor --test`