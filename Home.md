# Welcome to the sandypi wiki!

This wiki will grow in time. At the moment is dedicated to the app development.

At the moment the app is not that complex but some details can be useful if you want to start putting some time into its development.

If something is not clear or you need help open an issue.


## Visual Studio Code debugging setup

The project is developed with VS Code. It is possible to setup the debugger to run the flask server with some simple steps:
* create a launch.json file
* add a configuration
* select the Flask launch type
* insert "UIServer" as the application name

If you want to test the connection also from other devices it is necessary to add the following line in the "args" section of the launch.json configuration:
`"--host=0.0.0.0"`
Without this additional option the server will be available only on the running device at `127.0.0.1:5000`

To see the NCFeeder terminal windows it is possible to add an environment variable: `"SHOW_FEEDER_TERMINAL" : "true"`
See also ["Environmental variables"](#environmental-variables).

While coding the NCFeeder part, it is possible to set the `RUN_FEEDER_MANUALLY : "true"` environment variable. This variable stops the server to start automatically the NCFeeder process. The process can be started manually with: ```(env)> python NCFeeder/run.py```

**IMPORTANT NOTE:** vscode debugger do not send the SIGKILL and for this reason the feeder process is not stopped automatically. To kill the subprocess it is necessary to use CTRL+C in the terminal window. When working on the NCFeeder it may be easier to let the server alive and refresh just the feeder script by setting the RUN_FEEDER_MANUALLY variable.

## Environmental variables

Development environmental variables can be set in the .env file (flask uses python-dotenv module to keep track of environmental variables).

Production environmental variables must be set in the .flaskenv file.

The .env file is not under source control. You can copy the .env.template file and set the variables as you need.

With VSCode is possible to set also "launch configuration" specific variables by setting them in the launch.json file in the 'env' section.

## Python dependencies

To update the requirements.txt file (necessary when a new python module is added to the environment) run the `update_requirements.bat`

If you are developing on linux you can find the correct pip freeze sequence inside that .bat file


## Flask database

The project uses flask-migrate.
When the database requires a schema variation, it is necessary to use the `flask db migrate` command as explained in `UIserver/database.py`.

Flask-migrate is a powerful tool to manage the migration between versions automatically and allow to update from one version of the schema to another flawlessly


## Compatibility

The software is intended to run primarily on a Raspberry Pi. For this reason, before mergin the pull requests, testing on that platform must be performed.

## How to help

If you have an idea code it and open a pull request or if you are unsure open an issue and we will discuss about it.

If you want to contribute but you don't know what to do, check the issues to find something that requires attention or open the project with an extension that allows you to see the "TODO" comments in the program. I do not copy all of them as issues but there may be something interesting there.