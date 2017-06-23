The following config files are _examples_ of local config files for each SDK. You should create a config file with settings appropriate for your environment and objectives. For full documentation of config file options, see [Config Files](Config-Files).

The default path for local config files when using `sdkBuilder.js` is `platform-client-sdk-common/resources/sdk/<language>/localConfig.(yml|json)`. If both a .json and .yml file of the same name exist, the JSON file will be used.

# Java SDK

**localConfig.yml**

```yaml
---
envVars:
  jenkinsOverrides:
    WORKSPACE: "/git"
    BUILD_NUMBER: 900
    INCREMENT_POINT: true
  pureCloud:
    # Set this to true or provide client credentials to generate notification models
    EXCLUDE_NOTIFICATIONS: false
    PURECLOUD_CLIENT_ID: "xxx"
    PURECLOUD_CLIENT_SECRET: "xxx"
    PURECLOUD_ENVIRONMENT: "mypurecloud.com"
overrides:
  settings:
    enableLoggerColor: true
  stageSettings:
    build:
      compileScripts:
      - type: shell
        path: compile.sh
        args:
        - package
        - "${SDK_REPO}/build"
    postbuild:
      gitCommit: false
      publishRelease: false
      postRunScripts: []
```

# JavaScript SDK

**localConfig.yml**

```yaml
---
---
envVars:
  jenkinsOverrides:
    WORKSPACE: "/git"
    BUILD_NUMBER: 900
    INCREMENT_POINT: true
  pureCloud:
    # Set this to true or provide client credentials to generate notification models
    EXCLUDE_NOTIFICATIONS: false
    PURECLOUD_CLIENT_ID: "71190cb9-b81f-4fae-bf4a-8f7fcf94152b"
    PURECLOUD_CLIENT_SECRET: "nK_iPQ6vt5_YnZ4R3E2UAh-RUSh8G4t-I7ikxGZCuDw"
    PURECLOUD_ENVIRONMENT: "mypurecloud.com"
overrides:
  settings:
    enableLoggerColor: true
```

