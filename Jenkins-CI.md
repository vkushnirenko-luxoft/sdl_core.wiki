[1. Introduction](https://github.com/vkushnirenko-luxoft/sdl_core/wiki/Jenkins-CI#1-introduction)
[2. Definitions](https://github.com/vkushnirenko-luxoft/sdl_core/wiki/Jenkins-CI/_edit#2-definitions)
3. Build jobs
4. Test jobs
5. Triggers
6. Github PR status
7. Notifications
8. Related articles

# 1. Introduction
The main criteria of correct development process is that branch develop is built and tested with success status. Jenkins runs develop builds every night, every new commit and every new pull request. Jenkins web console consists the view ["develop"](http://opensdl-jenkins.luxoft.com:8080/view/develop/) which includes all jobs related to the branch "develop".

# 2. Definitions

**Build** - a process of checking source code and compiling binaries. Build is run on Jenkins server periodically

**ATF tests** - Jenkins jobs which run test sets on ATF framework

**Github PR status** - status which leaved by job in pull requests
