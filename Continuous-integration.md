**Continuous integration** (CI) is the practice of merging all developer working copies to a remote repository several times a day. 

The structure of Github repository consists of branches: master, develop, releases, features and fixes. The main branch for development named develop. New branches created from develop and push ready features into develop as well. From develop release engineer creates releases and merges into master.

The main criteria of proper working development team is the branch "develop" is able to be compiled and passes all necessary tests:
- code style checking
- static analyze of code
- compilation
- unit testing
- smoke testing
- regression testing. 

Let's look at each item in more detail.

## Code style checking
This ensures that the code adheres to a coding style and executed by the command
```
./tools/infrastructure/check_style.sh
```
// AKutsan : Specify list of jobs that checks it on develop branch 

## Static analyze
Helps to ensure that the code adheres to industry standards
```
cppcheck --force -isrc/3rd_party -isrc/3rd_party-static --quiet --error-exitcode=1 src
```
// AKutsan : 3rd party libraries should no be checked for a style. 


## Compilation
```
mkdir build && cd build
cmake ..
make && make install
```
Compilation should be performed with different keys:

 *BUILD_TESTS:
   - ON
   - OFF
-DEXTENDED_POLICY=EXTERNAL_PROPRIETARY
-DEXTENDED_POLICY=HTTP
-DEXTENDED_POLICY=PROPRIETARY

Example:
```
cmake .. -DBUILD_TESTS=ON -DEXTENDED_POLICY=EXTERNAL_PROPRIETARY
```
// AKutsan Specity what jobs run this checks and when

## Unit testing
Validates that each unit of the software performs as designed. 
// AKutsan : need to specufy that cmake should be performed with  -DBUILD_TESTS=ON
```
make test
```

## Smoke testing
Executes ([smoke_tests.txt](https://github.com/smartdevicelink/sdl_atf_test_scripts/blob/develop/test_sets/smoke_tests.txt)) that aim at ensuring that the most important functions work

## Testing
Shows that feature works properly.

## Regression testing 
Shows that other features still work.

# Why CI system?

CI system is used to:
- automate processes described above
- use identical environment
- send email notifications
- show and save results on public place.

To be sure that CI system works properly, two independent systems work at the same time:
* [Jenkins CI](http://opensdl-jenkins.luxoft.com:8080/) 
* [Travis](https://travis-ci.org/smartdevicelink/sdl_core)

# Travis
This is free on-line CI system and has limit for running job more than 50 minutes. Travis do not run test jobs. It configured as a file in source code [.travis.yml](https://github.com/smartdevicelink/sdl_core/blob/develop/.travis.yml). 

# Jenkins 
This runs as dedicated server. It can build and test jobs without limitations. 

The list of checks on Jenkins CI system of the `develop` by [link](http://opensdl-jenkins.luxoft.com:8080/view/develop/):

| Job | Trigger | Description |
|:---|---|---|
| OpenSDL_PR <br/> [![Build Status](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/OpenSDL_PR/badge/icon)](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/OpenSDL_PR/)   | Every pull request into `develop` (creation, pushing commit or phrase `Rebuild required` | Checks style, static_analyze, compilation, unit tests  |
| develop_push_fast <br/> [![Build Status](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_push_fast/badge/icon)](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_push_fast/)  | Every push into "develop"  | Runs check style, static analyze  |
| develop_push_build <br/> [![Build Status](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_push_build/badge/icon)](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_push_build/)  | Every push into "develop" | Compiles with key (-DBUILD_TESTS=OFF)  |
| develop_push_unit_tests <br/> [![Build Status](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_push_unit_tests/badge/icon)](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_push_unit_tests/)  | Every push into "develop"  | Compiles with key `-DBUILD_TESTS=ON` and runs unit tests  |
| develop_nightly <br/> [![Build Status](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_nightly/badge/icon)](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_nightly/) | Every night | Builds with key -DBUILD_TESTS=OFF and runs [tests for delivered features](http://opensdl-jenkins.luxoft.com:8080/view/%20delivered%20features/) and smoke tests [develop_atf_smoke](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_atf_smoke/) |
| develop_nightly_coverage <br/> [![Build Status](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_nightly_coverage/badge/icon)](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_nightly_coverage/) | Every night  | Checks code style, static analyze, compiles with key -DBUILD_TESTS=ON, unit tests, unit tests coverage  |
| develop_weekly_multibuild <br/>[![Build Status](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_weekly_multibuild/badge/icon)](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_weekly_multibuild/)  | Weekly  | Only compiles with keys: <br/>`-DEXTENDED_POLICY=PROPRIETARY`<br/> `-DEXTENDED_POLICY=EXTERNAL_PROPRIETARY`<br/> `-DEXTENDED_POLICY=HTTP`<br/> `-DBUILD_TESTS=ON`<br/> `-DBUILD_TESTS=OFF`<br/> `-DENABLE_LOG=ON`<br/> `-DENABLE_LOG=OFF`<br/> `-DENABLE_SECURITY=ON`<br/> `-DENABLE_SECURITY=OFF`<br/> totally 24 builds |



# Regression testing 

The purpose of regression testing is to ensure that changes have not introduced new faults. One of the main reasons for regression testing is to determine whether a change in one part of the software affects other parts of the software.

Regression tests run weekly on [Jenkins CI server](http://opensdl-jenkins.luxoft.com:8080/view/%20Regression/). CI runs 3 builds with policies and then each build triggers appropriate test.

Policies:
* EXTERNAL_PROPRIETARY
* HTTP
* PROPRIETARY

Test sets:
```
https://github.com/smartdevicelink/sdl_atf_test_scripts/blob/develop/test_sets/policies_happy_paths_EXTERNAL_PROPRIETARY.txt
https://github.com/smartdevicelink/sdl_atf_test_scripts/blob/develop/test_sets/policies_happy_paths_HTTP.txt
https://github.com/smartdevicelink/sdl_atf_test_scripts/blob/develop/test_sets/policies_happy_paths_PROPRIETARY.txt
https://github.com/smartdevicelink/sdl_atf_test_scripts/blob/develop/test_sets/policies_smoke.txt
https://github.com/smartdevicelink/sdl_atf_test_scripts/blob/develop/test_sets/rc_CLIMATE_RADIO.txt
https://github.com/smartdevicelink/sdl_atf_test_scripts/blob/develop/test_sets/smoke_tests.txt
```

To change policy run cmake with appropriate keys:
```
-DEXTENDED_POLICY=EXTERNAL_PROPRIETARY
-DEXTENDED_POLICY=HTTP
-DEXTENDED_POLICY=PROPRIETARY 
```

List of build jobs:
* [Regression_EXTERNAL_PROPRIETARY](http://opensdl-jenkins.luxoft.com:8080/view/%20Regression/job/Regression_EXTERNAL_PROPRIETARY/)
* [Regression_HTTP](http://opensdl-jenkins.luxoft.com:8080/view/%20Regression/job/Regression_HTTP/)
* [Regression_PROPRIETARY](http://opensdl-jenkins.luxoft.com:8080/view/%20Regression/job/Regression_PROPRIETARY/) 

List of test jobs:

- [Regression_EXTERNAL_PROPRIETARY_ATF_happy_paths](http://opensdl-jenkins.luxoft.com:8080/view/%20Regression/job/Regression_EXTERNAL_PROPRIETARY_ATF_happy_paths/)
- [Regression_HTTP_ATF_happy_paths](http://opensdl-jenkins.luxoft.com:8080/view/%20Regression/job/Regression_HTTP_ATF_happy_paths)
- [Regression_PROPRIETARY_ATF_happy_paths](http://opensdl-jenkins.luxoft.com:8080/view/%20Regression/job/Regression_PROPRIETARY_ATF_happy_paths/)
- [Regression_PROPRIETARY_ATF_policies_smoke](http://opensdl-jenkins.luxoft.com:8080/view/%20Regression/job/Regression_PROPRIETARY_ATF_policies_smoke/)
- [Regression_PROPRIETARY_ATF_rc_CLIMATE_RADIO](http://opensdl-jenkins.luxoft.com:8080/view/%20Regression/job/Regression_PROPRIETARY_ATF_rc_CLIMATE_RADIO/)
- [Regression_PROPRIETARY_ATF_smoke](http://opensdl-jenkins.luxoft.com:8080/view/%20Regression/job/Regression_PROPRIETARY_ATF_smoke/)