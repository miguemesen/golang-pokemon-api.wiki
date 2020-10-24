## Continuous Integration with Travis CI and golangci-lint
Add this block of code to your .travis.yml to start running golanci-lint

With golanci-lint in your .travis.yml file, every time Travis CI runs a test it will run your unit tests, if these tests don't pass Travis CI won't pass. Therefore, Heroku won't deploy.
![](https://github.com/miguemesen/golang-pokemon-api/blob/master/adding_linter.png?raw=true)

To start running your golanci-lint you need to add this Makefile to your project
![](https://github.com/miguemesen/golang-pokemon-api/blob/master/Makefile.png?raw=true)

## Examples of code and successful tests

### main_test.go
![](https://github.com/miguemesen/golang-pokemon-api/blob/master/main_test.png?raw=true)

### Successful run on Travis CI
![](https://github.com/miguemesen/golang-pokemon-api/blob/master/unitTest_results.png?raw=true)