**Continuous integration** (CI) is the practice of merging all developer working copies to a remote repository several times a day. 

The structure of Github repository consists of branches: master, develop, releases, features and fixes. The main branch for development named develop. New branches created from develop and push ready features into develop as well. From develop release engineer creates releases and merges into master.

To check whether branch can be merged into develop it is necessary to run after merging:
- check of code style which helps to ensure that the code that adheres to a coding standard, 
- static analyze of code which helps to ensure that the code adheres to industry standards,
- compilation with different modifications,
- unit testing which validates that each unit of the software performs as designed, 
- smoke testing which shows that application can start,
- testing of product which shows that feature works properly.
- regression testing which shows that other features still work.

CI system is used to automate above steps. To be sure that CI system works properly, two independent systems work at the same time:
* [Jenkins CI](http://opensdl-jenkins.luxoft.com:8080/) 
* [Travis](https://travis-ci.org/smartdevicelink/sdl_core/pull_requests)

# Travis
This is free on-line CI system and has limit for running job more than 50 minutes. Travis do not run test jobs. It configured as a file in source code [.travis.yml](https://github.com/smartdevicelink/sdl_core/blob/develop/.travis.yml). 

# Jenkins 
This runs as dedicated server. It can build and test jobs. 

There are sets of 3 build jobs for each feature on Jenkins CI as shown in next list:

|Job                |   Description             |  Triggered test jobs |
|:----------------------|---------------------------|------------------|
|NIGHTLY_feature    | Compiles code and runs every night checks style, static analyze, unit tests | NIGHTLY_ATF_feature, NIGHTLY_ATF_feature_Smoke   |
|PR_feature         | Compiles code and runs after pull request created from fork branch into smartdevicelink feature branch | PR_ATF_feature_Smoke|
|PUSH_feature       | Compiles code and runs with pushing commit into feature branch | PUSH_ATF_feature, PUSH_ATF_feature_Smoke |

Test jobs download application, start it and run tests.

# Regression testing 
This is a type of software testing that ensures that previously developed and tested software still performs the same way after it is changed or interfaced with other software. Changes may include software enhancements, patches, configuration changes, etc. During regression testing, new software bugs or regressions may be uncovered. Sometimes a software change-impact analysis is performed to determine which areas could be affected by the proposed changes. These areas may include functional and non-functional areas of the system. 

The purpose of regression testing is to ensure that changes such as those mentioned above have not introduced new faults. One of the main reasons for regression testing is to determine whether a change in one part of the software affects other parts of the software.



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