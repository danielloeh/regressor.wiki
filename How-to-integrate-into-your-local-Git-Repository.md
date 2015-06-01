In case you want to versionize your testcase configuration (sites.json), The easiest way would be to create a new repository with the regressor as submodule.

1. Create a new local repository:

    `git init my_regressor_config`

    `cd my_regressor_config`
    
2. Add regressor as submodule:

    `git submodule add https://github.com/danielloeh/regressor.git`

3. Create your own testcase config

    `mv ./regressor/sites.example.json ./sites.json`

    *modify*

4. run regressor

    `cd regressor`

    `./run.sh ../sites.json`