Setup all the declarations

```
var besc_client = require("besc-ess-nodejs-client");

var projectCodeName = "project1";
var projectAPIKey = "abc123";

var keypair = new besc_client.keyPair(projectCodeName , projectAPIKey);

const helper = besc_client.helper;

var hostUrl = "https://api.besc.online";

var host_client = new besc_client.Host(hostUrl);

// Or you can use the default Url
// var host_client = besc_client.Host.createDefault();
```

## Get baseline
```

(async ()=>{
    var baseline = await helper.getBaseline(host_client, keypair);

    console.log(baseline);
})();
```

## Get Formulas
```
(async ()=>{
    var formulas = await helper.getAllFormulas(host_client, keypair);

    console.log(formulas);
})();
```

## Get Last Data Submitted
```
(async () =>{ 

    try{
        var response = await besc_client.API.getLastData(host_client, keypair);

        //console.log(response);
    }
    catch(apiError){
        // apiError.statusCode - request http status code
        // apiError.error - error message that send back from server
        //console.log(apiError);
    }
})();
```

## Get Project Data
```
(async () =>{ 

    var options = queryOptions;

    options.limit = 5;

    try{
        var response = await besc_client.API.getProjectData(host_client, keypair, queryOptions);

        //console.log(response);
    }
    catch(apiError){
        // apiError.statusCode - request http status code
        // apiError.error - error message that send back from server
        //console.log(apiError);
    }
})();
```