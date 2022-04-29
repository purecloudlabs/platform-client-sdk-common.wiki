1. Set up openapi-generator
    1. Clone https://github.com/purecloudlabs/openapi-generator
    1. In the openapi-generator directory, 
    1. install the java jdk and ensure the `JAVA_HOME` environment variable is set
    1. install maven and ensure the `MAVEN_HOME` environment variable is set
    1. run `mvn clean package`
1. Clone https://github.com/MyPureCloud/platform-client-sdk-common
1. Create/edit template files
    1. base templates are here: https://github.com/purecloudlabs/openapi-generator/tree/master/modules/openapi-generator/src/main/resources
    1. overrides for those templates go in `resources/sdk/{language}/templates`
1. Create/edit config files
    1. the config file can be edited if needed but the localconfig allows overrides for most properties
    1. a localconfig will likely be needed (see https://github.com/purecloudlabs/platform-client-sdk-common/wiki/Local-Config-File-Samples)
    1. ensure either the config or localconfig have the correct `jarPath` for the `swaggerCodegen` or the `WORKSPACE` environment variable is set correctly in the localconfig
1. To build an sdk and run unit tests, 
    1. install `node-gyp` (instructions: https://github.com/nodejs/node-gyp)
        1. on Windows ensure the `Windows 8.1 SDK` is installed
        1. run the *Visual Studio 2017 Installer* and go to *Individual Components*
        1. select `Windows 8.1 SDK` and install
    1. run `npm install`
    1. `node sdkBuilder.js --sdk {language}`. 
        1. `{language}` options are the folder names located in `/resources/sdk/`
    1. Run `node sdkBuilder.js` to see CLI options.
