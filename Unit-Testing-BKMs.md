
# Mocking Jenkins Dependencies
Always leverage the builtin capabilities of the Jenkins-Spock framework for mocking Jenkins plugins. For example, if you come across the following error when unit testing your code:
```
java.lang.IllegalStateException: During a test, the pipeline step [stepName] was called but there was no mock for it.
```
The error above denotes that the code under test calls a pipeline step `stepName` but there is no mock for it. You are able to explicitly mock the pipeline step using `explictlyMockPipelineStep` method available in the Jenkins-Spock framework. However it is recommended that the plugin that contains the corresponding step be added as a dependency in the `build.gradle` file. For instructions on how to do this, refer to the [Add plugin dependency to Gradle](#add-plugin-dependency-to-gradle) section.

## Add plugin dependency to Gradle
1. Note the name of the Pipeline Step to add.
2. Go to [Pipeline Steps Reference](https://www.jenkins.io/doc/pipeline/steps/) page.
3. Use your browser and search for the Pipeline Step within the page.
4. If the Pipeline Step is found, click on the Pipeline that it belongs to, the page for the respective Pipeline should open.
5. Under the heading click on the `View this plugin on the Plugins site` link, the plugins.jenkins.io page should open.
6. In the plugins.jenkins.io page note the ID for the Pipeline. You will use this ID in the next step.
7. Go to [Maven Repository](https://mvnrepository.com/) page.
8. Enter the ID in the search, and locate the result from the results displayed, click on the respective link.
9. In the page, click on the `Jenkins Releases` tab.
10. If you know the version then click it, otherwise click on the latest version that is listed.
11. In the Gradle tab, note the group, name and version.
12. Edit the `build.gradle` file, add the dependency found above to the dependencies section.

# Mocking Environment Variables
Always ensure the source code under test uses one of the following idioms for getting or setting Environment Variables, doing this will simplify the ability to mock environment variables in the unit test:
- Getting the value of an environment variable
  - `env.VARIABLE`
  - `env[VARIABLE]`
  - `"${env.VARIABLE}"`
- Setting the value of an environment variable
  - `env.VARIABLE = VALUE`
  - `env[VARIABLE] = VALUE`

## Testing environment variables
Within your unit tests, environment variables are set using the `.getBinding().setVariable('name', 'value')` idiom. Where the name is `env` and the value is a map you define within your unit test. The map should define all environment variables the code under test expects, likewise the map can be used to assert any environment variables that the code under test sets.

A good example of this practice is the [EdgeXSetupEnvironmentSpec](https://github.com/edgexfoundry/edgex-global-pipelines/blob/master/src/test/groovy/edgeXSetupEnvironmentSpec.groovy)

# Mock external shared library methods
The `edgex-global-pipelines` Jenkins shared library consists of multiple scripts exposing methods for various functional areas, where each script is named after the particular functional area it serves. The shared library includes a `EdgeX` script that serves as utility library containing methods that are shared amongst other scripts.


## Integration Testing
- Implement best practice for **mocking external PSL function calls**
   - Updated unit tests that mock edgeX PSL function calls to use `explicitlyMockPipelineVariable` method instead of `explicitlyMockPipelineStep`. Even though both can be used to mock function calls, the latter is intended to be used to mock Jenkins Plugins, the former is used to mock variables, which seem to work fine for mocking edgeX PSL functions.
   - Removed the use of `loadPipelineScriptForTest` to load dependent edgeX PSL scripts. Unless creating integration tests, functions from dependent edgeX PSL should be mocked using `explicitlyMockPipelineVariable` and their behavior set using `getPipelineMock` if needed.
   - The previous unit tests for `EdgeXReleaseDockerImageSpec` where technically integration tests, thus I moved those tests into a new Test Spec called `EdgeXReleaseDockerImageIntSpec` and created unit tests that were missing in the original Test Spec. There is no issue with creating Integration Test Specs (i.e. when testing code from multiple scripts), however it is recommended that the Spec Test be named as an IntSpec in order to differentiate between unit and integration tests.

- Implement best practice for **throwing and mocking errors**
   - Updated source code to leverage consistent pattern for exception handling; specifically to leverage `error` instead of `throw new Exception`, per the documentation `error` is best as it prints out a stack trace.
   - Removed unnecessary code that checks for variable nullabilty after [Elvis operator](https://groovy-lang.org/operators.html#_elvis_operator) is used to assign value to variable upon it being null.

- Implement best practice for **mocking internal PSL function calls**
   - The difficulties of mocking functions within the same script under test have been described here: https://github.com/ExpediaGroup/jenkins-spock/issues/78  Due to the nature of how edgeX PSL are written (typically comprised of multiple functionally cohesive methods) the workaround provided in the issue is complicated and doesn't scale well in our environment. For these reasons the method outlined below is being suggested.
   - This pattern was implemented for the `edgeXReleaseGitTag` PSL to serve as an example. The pattern involves separating the PSL into two groovy files. The contents of the two files depend on the layer in which the functions are within the PSL call tree. Functions at odd number layers will be added to the first file, and functions at even number layers will be added to the second file. For simplicity-sake the two files are named after the functional area in question; i.e.:  `edgeXReleaseGitTag.groovy` and `edgeXReleaseGitTagUtil.groovy`. Mocking of functions within the PSL follow the same pattern for external PSL function calls (see above). The only difference with this is that the scripts are (for the lack of a better word) name spaced for the respective functional area.
   - **NOTE** I am **not** suggesting that all edgeX PSL's be re-written using the technique described above. It is only being brought up as an alternative approach to writing PSL, if the DevOps developers deem it necessary due to difficulties with mocking of dependencies in the respective Test Spec.

![image](https://user-images.githubusercontent.com/3664215/88595450-cd92da00-d017-11ea-8838-d2c2f50b831a.png)

