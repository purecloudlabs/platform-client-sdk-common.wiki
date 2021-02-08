### Adding a resource to preprocess-swagger.js

In this example, we will add `/api/v2/groups/search` to `gc groups` as `gc groups search`  

Add the resource path to [resourceDefinitions.json](https://github.com/purecloudlabs/platform-client-sdk-common/blob/master/resources/sdk/clisdkclient/resources/resourceDefinitions.json). We want this to be a subcommand of `gc groups` so we'll set the `supercommand` to `groups` and tag it as `search`. The default behaviour is to pluralize all commands, `doNotPluralize` must be set to `true` to override this.
```
"/api/v2/groups/search": {
    "tag": "search",
    "supercommand": "groups",
    "doNotPluralize": true
},
```
Tags can also be used when adding a new command to override the default API tag in swagger. For example, the default tag for `/api/v2/authorization/divisions` is `authorization` so the tag was provided as `divisions` to give us the `gc divisions` command.  
It's important to note that if we had to add another resource under the `/api/v2/groups/search` API such as `/api/v2/groups/search/{groupId}`, it would need to be added explicitly also.


### Building the CLI
This example assumes you are set-up to build per the [instructions](https://github.com/purecloudlabs/platform-client-sdk-common/wiki/Building-Locally)

Run the following command from the root of `platform-client-sdk-common`
```
node sdkBuilder.js --sdk clisdkclient
```
If all goes well, the built CLI will be in `output/clisdkclient/bin`. Change directory to here and run using `./gc groups`. You should see `search` among the various commands.

### Overriding operationIds in preprocess-swagger.js

Let's assume we want the `GET` method to be named `results` instead of `get`. To do this we change the resource definition in `preprocess-swagger.js` to the following
```
"/api/v2/groups/search": {
    "tag": "search",
    "supercommand": "groups",
    "doNotPluralize": true,
    "get": {
        "operationId": "results"
    },
    "post": {}
},
```
The reason for adding in the empty "post" definition is when one method is specified, all other methods will be excluded unless explicitly specified also.  
After rerunning the build, `GET` and `POST` should appear as `results` and `create` respectively under `gc groups search`

### Entity listing pagination for GET resources

Some APIs employ entity listing pagination for GET methods. Pagination support is automatically applied to all top-level API resources such as `/api/v2/users`. When adding another GET resources with this type of pagination or overriding the operationId for the GET method of the top-level resource, `entityListing` must be set to `true` in the resource definitions to enable pagination.