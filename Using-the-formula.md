```
var besc_client = require("besc-ess-nodejs-client");

var projectCodeName = "project1";
var projectAPIKey = "abc123";

var keypair = new besc_client.keyPair(projectCodeName , projectAPIKey);

const helper = besc_client.helper;

var hostUrl = "https://api.besc.online";

var host_client = new besc_client.Host(hostUrl);

(async ()=>{
    var formulas = await helper.getAllFormulas(host_client, keypair);

/* you can declare your own formula just to test it 

// formulas["volumetricWeight"] = new Formula("volumetricWeight",  ["h","w","d"], " h * w * d / 1000" );
*/

    // now you can use the formula you get from the besc data api
    // in this example, the formula name is : volumetricWeight
    formulas["volumetricWeight"].applyFieldsValues({h: 20, w: 20, d: 20});

    var calculatedValue = formulas["volumetricWeight"].calculate();

    // the formula is h * w * d /1000
    // it should return 8
    console.log(calculatedValue);

    // to duplicate another instances for it to have different fieldValue
    var volumetricWeightDuplicate = formulas["volumetricWeight"].duplicate();

    volumetricWeightDuplicate.applyFieldsValues({h: 10, w: 10, d: 10});

    var calculatedValue2 = volumetricWeightDuplicate.calculate();

    // it should return 1
    console.log(calculatedValue2);

    calculatedValue = formulas["volumetricWeight"].calculate();

    // it will still be 8, as the value of h, w and d is 20
    console.log(calculatedValue);
})();

```

### Formula in formula model

The 3rd argument can only be used locally, it will not included in the project data of the which will send to Data API
```
new Formula("volumetricWeight",  ["h","w","d"], " h * w * d / 1000" );
```