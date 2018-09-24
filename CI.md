[1. Introduction](https://github.com/vkushnirenko-luxoft/sdl_core/wiki/Jenkins-CI#1-introduction) <br>
[2. Definitions](https://github.com/vkushnirenko-luxoft/sdl_core/wiki/Jenkins-CI/_edit#2-definitions)<br>
[3. Build jobs](https://github.com/vkushnirenko-luxoft/sdl_core/wiki/Jenkins-CI/_edit#3-build-jobs)<br>
[4. Test jobs](https://github.com/vkushnirenko-luxoft/sdl_core/wiki/Jenkins-CI/_edit#4-test-jobs)<br>
[5. Triggers](https://github.com/vkushnirenko-luxoft/sdl_core/wiki/Jenkins-CI/_edit#5-triggers)<br>
[6. Github PR status](https://github.com/vkushnirenko-luxoft/sdl_core/wiki/Jenkins-CI/_edit#6-github-pr-status)<br>
[7. Notifications](https://github.com/vkushnirenko-luxoft/sdl_core/wiki/Jenkins-CI/_edit#7-notifications)<br>

# 1. Introduction

The main criteria of correct development process is that branch develop is built and tested with success status. Jenkins runs develop builds every night, every new commit and every new pull request. Jenkins web console consists the view ["develop"](http://opensdl-jenkins.luxoft.com:8080/view/develop/) which includes all jobs related to the branch "develop".

# 2. Definitions

**PR** - Pull request into "develop" branch

**Build** - a process of checking source code and compiling binaries. Build is run on Jenkins server periodically

**ATF tests** - Jenkins jobs which run test sets on ATF framework

**Github PR status** - status which leaved by job in pull requests

# 3. Build jobs

The main page of Jenkins CI is shown below

![CI](https://github.com/vkushnirenko-luxoft/images/blob/master/develop.png)

Branch "develop" has a set of jobs

| Job name | Trigger | Description | Github PR status |
|---|---|---|---|
| [develop_nightly](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_nightly/) | nightly timer | build | |
| [develop_nightly_coverage](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_nightly_coverage/) | nightly timer | build, coverage reports | |
| [develop_push_build](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_push_build/) | push | build |  |
| [develop_push_fast](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_push_fast/) | push | check style, cppcheck |  |
| [develop_push_unit_tests](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_push_unit_tests/) | push | build with unit tests |  |
| [develop_weekly_multibuild](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_weekly_multibuild/) | nightly timer | build, 24 jobs with parameters: <br><ul><li> BUILD_TESTS : ON OFF </li><li> ENABLE_LOG : ON OFF </li><li> ENABLE_SECURITY : ON OFF </li><li> EXTENDED_POLICY : PROPRIETARY/EXTERNAL_PROPRIETARY/HTTP </li></ul> |  |
| [OpenSDL_PR](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/OpenSDL_PR/) | PR | build with unit tests | Pull_Request_UT, Check style |

# 4. Test jobs

| Job name | Trigger | Description | Github PR status |
|---|---|---|---|
| [develop_atf_smoke](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_atf_smoke/) | [develop_nightly](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_nightly/), <br>[develop_push_build](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/develop_push_build/) | ATF tests: smoke_tests.txt | |
| [PR_smoke](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/PR_smoke/) | [OpenSDL_PR](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/OpenSDL_PR/) | ATF tests: smoke_tests.txt | Smoke tests |

# 5. Triggers

There are 3 types of triggers:
1.  Timer
1.  Push
1.  PR
1.  From parent job.

# 6. Github PR status

| PR is successful | PR is failed |
|----|----|
|![success](https://github.com/vkushnirenko-luxoft/images/raw/master/pr_status.png)|![failed](https://github.com/vkushnirenko-luxoft/images/raw/master/pr_status_f.png) |

At present 5 statuses are published on Github: 3 from Jenkins, 2 from Travis.

All statuses can be 2 types: success ![good](https://github.com/vkushnirenko-luxoft/images/blob/master/good.png) or failure ![bad](https://github.com/vkushnirenko-luxoft/images/blob/master/bad.png)

Detailed log of each job can be open by clicking on the word **Details** on the right.

As mentioned above when pull request is created or changed with new commit Jenkins starts the job [OpenSDL_PR](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/OpenSDL_PR/). This job sends statuses to Github:
* **Check style** - status of style check (command ./tools/infrastructure/check_style.sh)
* **Pull_Request_UT** - status of building and unit tests running

If **Pull_Request_UT** is "Success" then test job PR_Smoke starts. And sends its status to Github:
* **Smoke tests** - status of [PR_Smoke](http://opensdl-jenkins.luxoft.com:8080/view/develop/job/PR_smoke/).

Also another CI system Travis starts similar jobs and sends its statuses:
* **continuous-integration/travis-ci/pr** - style check, cppcheck, build and unit tests on the new commit on branch "develop"
* **continuous-integration/travis-ci/push** - the same operations on the HEAD commit of fork branch.

# 7. Notifications

In case of failed job Jenkins sends email notifications to developer - author of commit and list of recipients:

| build jobs | test jobs |
|----|----|
| <ul><li> [LuxoftAKutsan](http://github.com/LuxoftAKutsan) </li><li> [AStasiuk](http://github.com/AStasiuk) </li><li> [MGhiumiusliu](http://github.com/MGhiumiusliu)  </li><li> [vkushnirenko-luxoft](http://github.com/vkushnirenko-luxoft) </li></ul> |  <ul><li> [LuxoftAKutsan](http://github.com/LuxoftAKutsan) </li><li> [AStasiuk](http://github.com/AStasiuk) </li><li> [MGhiumiusliu](http://github.com/MGhiumiusliu)  </li><li> [vkushnirenko-luxoft](http://github.com/vkushnirenko-luxoft) </li><li> [DBoltovskyi](http://github.com/DBoltovskyi)  </li><li> [GetmanetsIrina](http://github.com/GetmanetsIrina)  </li><li> [HSavynetska](http://github.com/HSavynetska)  </li></ul> |
