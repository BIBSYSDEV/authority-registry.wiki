# Quickstart

To build the project, run 

```
    # *nix
    $ ./gradlew build

    # Windows
    > gradlew.bat build
```

# Long form

## Initial setup

The application is built using the following languages:

 * Java
 * Javascript

The stylesheet expectations (found in ```config/```) for these languages are encoded in checkstyle and pmd and builds will fail if these tests do not pass.

The application has the following dependencies:
 
 * Gradle
 * NodeJS
 * NPM

Running the command ```./gradlew setupDev``` will check and report on *or* set up the local development environment. Adding the flag "--upgrade" will also upgrade the environment to the relevant versions.

## Build the project

To build the project, run

```
    ./gradlew build test
```

When building the project for the first time, you will be prompted to build and run the [Authority registry infrastructure project](https://github.com/BIBSYSDEV/authority-registry-infrastructure), which will provide the infrastructure needed to build, test and deploy the application on AWS.

Authority registry is is divided into several submodules:

 * API — APIs exposed by the authority registry application
 * Common — common utilities shared by other modules
 * Cypress — behaviour testing for project
 * Dynamo — connector for DynamoDB
 * Validation — semantic validation for structured, schema-free data

Each module can be built independently using gradle.