We use mocha for unit tests, which can be installed using:

`npm install -g  mocha`

The unit tests are divided into 2 folders:

* test - 'real' unit tests that have no external dependencies
* integration_tests - these tests depend on having a local CouchDB instance and connectivity to a stubbed Velocix Server-side routing interface hosted on our webserver.

To run the tests, make sure you are in the uppermost directory of the repo:

`mocha --recursive --reporter list tests`

or

`mocha --recursive --reporter list integration-tests`