### Adding a resource to preprocess-swagger.js

In this example, we will add `/api/v2/groups/search` to `gc groups` as `gc groups search`  

Add the resource path to [resourceDefinitions.json](https://github.com/purecloudlabs/platform-client-sdk-common/blob/master/resources/sdk/clisdkclient/resources/resourceDefinitions.json). We want this to be a subcommand of `gc groups` so we'll set the `supercommand` to `groups` and name it as `search`.
```
"/api/v2/groups/search": {
    "name": "search",
    "supercommand": "groups",
},
```
Names can also be used when adding a new command to override the default API tag in swagger. For example, the default tag for `/api/v2/authorization/divisions` is `authorization` so the name has been provided as `divisions` to give us the `gc divisions` command.  
It's worth noting that if we had to add another resource under the `/api/v2/groups/search` API such as `/api/v2/groups/search/{groupId}`, it would need to be added explicitly also.


### Building the CLI
This example assumes you are set-up to build per the [instructions](https://github.com/purecloudlabs/platform-client-sdk-common/wiki/Building-Locally)

Run the following command from the root of `platform-client-sdk-common`
```
node sdkBuilder.js --sdk clisdkclient
```
If all goes well, the built CLI will be in `output/clisdkclient/bin`. Change directory to here and run using `./gc groups`. You should see `search` among the various commands.

### Overriding operationIds in preprocess-swagger.js

Every operation has what's called an operationId in swagger. For `GET /api/v2/groups/search` this is getGroupsSearch. The generation process has been designed to map operations to command names using the following logic:
* GET of a top-level resource (e.g. /api/v2/users) will become `list`.
* GET of an individual item (e.g. /api/v2/users/{userId}) will become `get`.
* POST will become `create`.
* PUT and PATCH will become `update`. If both methods are available on a path then there will be a naming collision and this will cause a compiler error. This is intentional and the person adding the resource will have to choose appropriate names for the PUT and PATCH commands.
* DELETE will become `delete`.

We can override that behaviour by setting the command name. Let's assume we want the `GET` method to be named `results` instead of `get`. To do this we change the resource definition in `preprocess-swagger.js` to the following
```
"/api/v2/groups/search": {
    "name": "search",
    "supercommand": "groups",
    "get": {
        "name": "results"
    },
    "post": {}
},
```
The reason for adding in the empty "post" definition is when one method is specified, all other methods will be excluded unless explicitly specified also.  
After rerunning the build, `GET` and `POST` should appear as `results` and `create` respectively under `gc groups search`

### Entity listing pagination for GET resources

Some APIs employ `EntityListing` pagination for GET methods. Pagination support is automatically applied to all API resources with `EntityListing` responses.  
2 flags are added to these commands:  
* `--autopaginate` or `-a`. Setting this will cause the CLI to paginate through the API and print the output with all page information stripped
* `--stream` or `-s`. Setting this will cause the CLI to paginate through the API and print each page as it is fetched retaining page information

## Adding custom commands

In some cases, it may be necessary to create a command that calls multiple API methods to obtain the results, or have totally custom behaviour such as the notifications commands connecting to a WebSocket and printing messages to stdout.  

#### Custom API commands

The [usage commands](https://github.com/purecloudlabs/platform-client-sdk-common/tree/master/resources/sdk/clisdkclient/extensions/cmd/usage) are the best reference for this.  

* Create a folder under [extensions/cmd](https://github.com/purecloudlabs/platform-client-sdk-common/tree/master/resources/sdk/clisdkclient/extensions/cmd) with the name of the command. In the following example, it would be named `mycustomcommand`
* Create 2 `.go` files in the folder; one with an appropriate name and the other postfixed with `_test`. In the following example, they would be named `mycustomcommandquery.go` and `mycustomcommandquery_test.go`

The main file will contain your command logic.
The package name of both files must match the command name, for example, `gc usage` has the package name `usage`.
If the command hasn't been defined in `resourceDefinitions` it must first be defined manually, it would look like so:
```
package mycustomcommand

import (
	"github.com/spf13/cobra"
)

var mycustomcommandrootCmd = &cobra.Command{
	Use:   "mycustomcommandroot",
	Short: "Manages Genesys Cloud mycustomcommandroot",
	Long:  `Manages Genesys Cloud mycustomcommandroot`,
}

func Cmdmycustomcommandroot() *cobra.Command {
	return mycustomcommandrootCmd
}
```

It's important that the func has the name Cmd[commandName] because this is used to add it to the `gc` root command.


We'll define a command named mycustomcommandCmd to carry out the query. This needs to be added to the mycustomcommandrootCmd command in the init function, and any flags are also defined here. For example:
```
func init() {
	mycustomcommandCmd.Flags().StringP("file", "f", "", "File name containing the JSON for creating a query")
	mycustomcommandCmd.Flags().IntP("timeout", "t", 0, "Maximum time to wait for the results (X minutes) to complete.  The code will wait 5 seconds between each call")
	
	mycustomcommandrootCmd.AddCommand(mycustomcommandCmd)
}
```

Define the operations used by the command as global variables. This is done to enable testing against the swagger definition.
```
var (
	mycustomcommandQueryOperation = models.HandWrittenOperation{
		Path:   "/api/v2/usage/query",
		Method: http.MethodPost,
	}
	mycustomcommandQueryResultsOperation = models.HandWrittenOperation{
		Path:   "/api/v2/usage/query/{executionId}/results",
		Method: http.MethodGet,
	}
)
```

Create the command and implement the Run function. The Run function will contain all the command logic
```
var mycustomcommandQueryCmd = &cobra.Command{
	Use:   "query",
	Short: "Creates a query for Genesys Cloud API Usage",
	Long:  `Creates a query for Genesys Cloud API Usage`,
	Args:  cobra.NoArgs,

        Run: func(cmd *cobra.Command, args []string) {
            ...
        }
}
```

Or, if the command takes arguments
```
var mycustomcommandQueryCmd = &cobra.Command{
	Use:   "query [queryId]",
	Short: "Creates a query for Genesys Cloud API Usage",
	Long:  `Creates a query for Genesys Cloud API Usage`,
	Args:  cobra.ExactArgs(1),

        Run: func(cmd *cobra.Command, args []string) {
            ...
        }
}
```

The implementation of the Run function is dependent on what the objectives of the command are. Some points to note are as follows.  

Flags can be parsed as follows
```
timeout, _ := cmd.Flags().GetInt("timeout")
```
Or, for strings
```
timeoutStr, _ := cmd.Flags().GetString("timeout")
```

Arguments can be retrieved and added to the path like so
```
queryId, args := args[0], args[1:]
path := strings.Replace(mycustomcommandQueryOperation.Path, "{queryId}", fmt.Sprintf("%v", queryId), -1)
```

Input data passed as a file or piped to the command can be retrieved by
```
inputData := utils.ResolveInputData(cmd)
```

The API is called with retry logic using the following syntax. Set RetryMax to 0 for no retries in the case of connections errors, or rate limits. 
```
retryFunc := retry.RetryWithData(path, inputData, CommandService.Post)
retryConfig := &retry.RetryConfiguration{
	RetryWaitMin: 5 * time.Second,
	RetryWaitMax: 60 * time.Second,
	RetryMax:     20,
}
results, err := retryFunc(retryConfig)
```

Log errors to the log file, and stderr and exit the program with an exit code of 1 with
```
if err != nil {
	logger.Fatal(err)
}
```

Write the results to stdout with
```
utils.Render(results)
```

#### Testing for custom API commands

Unit tests for testing the operation method and path against the current swagger schema are essential in maintaining the quality and consistency of the CLI.

In the test file, firstly import the dependencies
```
import (
	"github.com/mypurecloud/platform-client-sdk-cli/build/gc/utils"
	"testing"
)
```

For each `HandWrittenOperation`, write a unit test with the following pattern to have it tested against thee swagger schema
```
func TestMycustomcommandQueryOperation(t *testing.T) {
	utils.TestAgainstSwaggerDefinition(t, mycustomcommandQueryOperation)
}
```