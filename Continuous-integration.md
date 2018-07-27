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
Jobs which run code style:
* [![Build Status](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_push_fast/badge/icon)](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_push_fast/) develop_push_fast
* [![Build Status](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/OpenSDL_PR/badge/icon)](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/OpenSDL_PR/) OpenSDL_PR
* [![Build Status](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_nightly_coverage/badge/icon)](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_nightly_coverage/) develop_nightly_coverage

## Static analyze
Helps to ensure that the code adheres to industry standards
```
cppcheck --force -isrc/3rd_party -isrc/3rd_party-static --quiet --error-exitcode=1 src
```
Keys `-isrc/3rd_party -isrc/3rd_party-static` mean that 3rd party libraries should no be checked for a style

Jobs which run static analyze:
* [![Build Status](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_push_fast/badge/icon)](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_push_fast/) develop_push_fast
* [![Build Status](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/OpenSDL_PR/badge/icon)](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/OpenSDL_PR/) OpenSDL_PR
* [![Build Status](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_nightly_coverage/badge/icon)](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_nightly_coverage/) develop_nightly_coverage

## Compilation
Compiling source code. It is performed by all jobs.
```
mkdir build && cd build
cmake ..
make && make install
```
Compilation should be performed with different keys:

```
BUILD_TESTS {ON OFF}
DEXTENDED_POLICY {EXTERNAL_PROPRIETARY HTTP PROPRIETARY}
ENABLE_LOG {ON OFF}
ENABLE_SECURITY {ON OFF}
```

All of that keys in all combinations run by job [![Build Status](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_weekly_multibuild/badge/icon)](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_weekly_multibuild/) develop_weekly_multibuild - totally 24 builds.

Example:
```
cmake .. -DBUILD_TESTS=ON -DEXTENDED_POLICY=EXTERNAL_PROPRIETARY
```

## Unit testing
Validating that each unit of the software performs as designed. 

```
cmake .. -DBUILD_TESTS=ON
make && make install
make test
```
Unit testing are performed by jobs:
* [![Build Status](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_push_unit_tests/badge/icon)](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_push_unit_tests/) develop_push_unit_tests
* [![Build Status](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/OpenSDL_PR/badge/icon)](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/OpenSDL_PR/) OpenSDL_PR
* [![Build Status](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_nightly_coverage/badge/icon)](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_nightly_coverage/) develop_nightly_coverage

## Smoke testing
Executing the list of tests [![Build Status](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_atf_smoke/badge/icon)](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_atf_smoke/) [smoke_tests.txt](https://github.com/smartdevicelink/sdl_atf_test_scripts/blob/develop/test_sets/smoke_tests.txt) that aim at ensuring that the most important functions work.

Triggered by: 
* [![Build Status](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_push_build/badge/icon)](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_push_build/) develop_push_build
* [![Build Status](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_nightly/badge/icon)](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_nightly/) develop_nightly

## Testing
Executing the list of feature tests. The listed in [test sets](https://github.com/smartdevicelink/sdl_atf_test_scripts/tree/develop/test_sets).

Performed by feature jobs. Does not start on `develop`

## Regression testing 
Checking that other features work.

Run next test set:

| ATF test Status | Test set | EXTENDED_POLICY | Build Status |
|--------------|----------|-----------------|-------------|
| [![Build Status](http://opensdl-jenkins.luxoft.com:8080/view/%20Regression/job/Regression_EXTERNAL_PROPRIETARY_ATF_happy_paths/badge/icon)](http://opensdl-jenkins.luxoft.com:8080/view/%20Regression/job/Regression_EXTERNAL_PROPRIETARY_ATF_happy_paths) | policies_happy_paths_EXTERNAL_PROPRIETARY.txt | EXTERNAL_PROPRIETARY | [![Build Status](http://opensdl-jenkins.luxoft.com:8080/view/%20Regression/job/Regression_EXTERNAL_PROPRIETARY/badge/icon)](http://opensdl-jenkins.luxoft.com:8080/view/%20Regression/job/Regression_EXTERNAL_PROPRIETARY/) |
| [![Build Status](http://opensdl-jenkins.luxoft.com:8080/view/%20Regression/job/Regression_HTTP_ATF_happy_paths/badge/icon)](http://opensdl-jenkins.luxoft.com:8080/view/%20Regression/job/Regression_HTTP_ATF_happy_paths/) | policies_happy_paths_HTTP.txt | HTTP | [![Build Status](http://opensdl-jenkins.luxoft.com:8080/view/%20Regression/job/Regression_HTTP/badge/icon)](http://opensdl-jenkins.luxoft.com:8080/view/%20Regression/job/Regression_HTTP/) |
| [![Build Status](http://opensdl-jenkins.luxoft.com:8080/view/%20Regression/job/Regression_PROPRIETARY_ATF_happy_paths/badge/icon)](http://opensdl-jenkins.luxoft.com:8080/view/%20Regression/job/Regression_PROPRIETARY_ATF_happy_paths/) <br/> [![Build Status](http://opensdl-jenkins.luxoft.com:8080/view/%20Regression/job/Regression_PROPRIETARY_ATF_rc_CLIMATE_RADIO/badge/icon)](http://opensdl-jenkins.luxoft.com:8080/view/%20Regression/job/Regression_PROPRIETARY_ATF_rc_CLIMATE_RADIO/) <br/>[![Build Status](http://opensdl-jenkins.luxoft.com:8080/view/%20Regression/job/Regression_PROPRIETARY_ATF_policies_smoke/badge/icon)](http://opensdl-jenkins.luxoft.com:8080/view/%20Regression/job/Regression_PROPRIETARY_ATF_policies_smoke/) <br/> [![Build Status](http://opensdl-jenkins.luxoft.com:8080/view/%20Regression/job/Regression_PROPRIETARY_ATF_smoke/badge/icon)](http://opensdl-jenkins.luxoft.com:8080/view/%20Regression/job/Regression_PROPRIETARY_ATF_smoke/) | policies_happy_paths_PROPRIETARY.txt <br/> rc_CLIMATE_RADIO.txt <br/> policies_smoke.txt <br/> smoke_tests.txt | PROPRIETARY | [![Build Status](http://opensdl-jenkins.luxoft.com:8080/view/%20Regression/job/Regression_PROPRIETARY/badge/icon)](http://opensdl-jenkins.luxoft.com:8080/view/%20Regression/job/Regression_PROPRIETARY/) |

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
| develop_weekly_multibuild <br/>[![Build Status](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_weekly_multibuild/badge/icon)](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_weekly_multibuild/)  | Weekly  | Only compiles code with keys: <br/>`EXTENDED_POLICY {PROPRIETARY, EXTERNAL_PROPRIETARY, HTTP}`<br/> `BUILD_TESTS {ON OFF}`<br/> `ENABLE_LOG {ON OFF}`<br/> `ENABLE_SECURITY {ON OFF}` - totally 24 builds |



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