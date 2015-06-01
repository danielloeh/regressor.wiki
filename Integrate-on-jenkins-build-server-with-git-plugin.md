If you have created a new repository with the regressor as submodule, following steps can help to use it on jenkins

1. Configure the git plugin to pull the current version of your enveloping project

2. Use as shell script

    `git submodule init`

    `git submodule update`

    `cd regressor`

    `git checkout v0.12`

    `./run.sh ../sites.json`