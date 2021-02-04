# Adding resources to the CLI

The tasks required to add a resource differ depending on whether the resource will be added as a new command, e.g. `gc users` or a subcommand of an existing command, e.g. `gc users permissions`

### Adding a resource to preprocess-swagger.js

In this example, we will add `/api/v2/groups/search` to `gc groups` as `gc groups search`  

Add the resource path to the `inclusionList` in [preprocess-swagger.js](https://github.com/purecloudlabs/platform-client-sdk-common/blob/master/resources/sdk/clisdkclient/scripts/preprocess-swagger.js). We want this to be a subcommand of `gc groups` so we'll tag it as `search`.
```
"/api/v2/groups/search": {
    tags: ["search"]
},
```
Tags can also be used when adding a new command to override the default API tag in swagger. For example, the default tag for `/api/v2/authorization/divisions` is `authorization` so the tag was provided as `divisions` to give us the `gc divisions` command.  
It's important to note that if we had to add another resource under the `/api/v2/groups/search` API such as `/api/v2/groups/search/{groupId}`, it would need to be added explicitly also.

### Adding to the exclusionList of post-process.js
**Note:** This step is only necessary if adding a command as a subcommand  

The codegen process will create a directory named `search` containing `search.go` with our API logic under the `cmd` directory of the [generated CLI](https://github.com/MyPureCloud/platform-client-sdk-cli/tree/main/build/gc/cmd).
We need to add `search` to the exclusionList or it will be added as a new command named `gc search`.  
Add `search` to the exclusionList of [post-process.js](https://github.com/purecloudlabs/platform-client-sdk-common/blob/master/resources/sdk/clisdkclient/scripts/post-process.js) to avoid this.

### Creating package root file
**Note:** This step is only necessary if adding a command as a subcommand  

In order to add our new `search` command to `gc groups` we have to create a new directory under [extensions/cmd](https://github.com/purecloudlabs/platform-client-sdk-common/tree/master/resources/sdk/clisdkclient/extensions/cmd) named `groups` containing `groupsroot.go`.  
The file will have the package name `groups` and import the full path of our `search` package (`github.com/mypurecloud/platform-client-sdk-cli/build/gc/cmd/search`). The `init` function will add our `search` command to the `groups` command.  
At the time of writing, this file has already been created to add a `members` command to the `groups` command so we will only have to make 2 additions for this example.  

Firstly import the `search` package
```
import "github.com/mypurecloud/platform-client-sdk-cli/build/gc/cmd/search"
```
or, using Go's multiple import syntax
```
import (
    "github.com/mypurecloud/platform-client-sdk-cli/build/gc/cmd/members"
    "github.com/mypurecloud/platform-client-sdk-cli/build/gc/cmd/search"
)
```

Secondly, in the `init` function, add our `search` command to the `groups` command
```
groupsCmd.AddCommand(search.Cmdsearch())
```

### Building the CLI
This example assumes you are set-up to build per the [instructions](https://github.com/purecloudlabs/platform-client-sdk-common/wiki/Building-Locally)

Run the following command from the root of `platform-client-sdk-common`
```
node sdkBuilder.js --sdk clisdkclient
```
If all goes well, the built CLI will be in `output/clisdkclient/bin`. Change directory to here and run using `./gc groups`. You should see `searchs` among the various commands, this is because the default behaviour is to pluralise all commands. We'll fix this in the next step.

### Overriding default pluralize behaviour

Add `search` to the `notPluralCommands` list in [general.go](https://github.com/purecloudlabs/platform-client-sdk-common/blob/master/resources/sdk/clisdkclient/extensions/utils/general.go) and rebuild.  

Run `./gc groups search` to see the list of commands exposed. At the time of writing, `/api/v2/groups/search` has a `GET` and `POST` method.
These will appear as `createssearch` and `getssearch`. We'll fix this in the next step.

### Truncating operationId in swagger-codegen

We need to remove `ssearch` from the `operationId`. To do this, add `ssearch` to the `idsToReplace` list in [GoCliClientCodegen.java](https://github.com/purecloudlabs/swagger-codegen/blob/master/modules/swagger-codegen/src/main/java/io/swagger/codegen/languages/GoCliClientCodegen.java) then rebuild swagger-codegen and the CLI.  
The commands under `gc groups search` should now appear as `create` and `get` for the `POST` and `GET` methods respectively.

### Overriding operationIds in preprocess-swagger.js

Let's assume we want the `GET` method to be named `results` instead of `get`. To do this we change the resource definition in `preprocess-swagger.js` to the following
```
"/api/v2/groups/search": {
    tags: ["search"],
    "get": {
        operationId: "results"
    },
    "post": {}
},
```
The reason for adding in the empty "post" definition is when one method is specified, all other methods will be excluded unless explicitly specified also.  
After rerunning the build, `GET` and `POST` should appear as `results` and `create` respectively under `gc groups search`

### Entity listing pagination for GET resources

Some APIs employ entity listing pagination for GET methods. When adding a resource with this type of pagination, the resource path needs to be added to the `listOverrides` list in  [commandservice.go](https://github.com/MyPureCloud/platform-client-sdk-cli/blob/main/build/gc/services/commandservice.go)