```
var dateConvert = require("../src/utils/dateConvert");

var besc_client = require("besc-ess-nodejs-client");

var projectCodeName = "project1";
var projectAPIKey = "abc123";

var keypair = new besc_client.keyPair(projectCodeName , projectAPIKey);

var hostUrl = "https://api.besc.online";

var host_client = new besc_client.Host(hostUrl);

const ProjectData = besc_client.ProjectData;
const Device = besc_client.Device;
const Formula = besc_client.Formula;
const helper = besc_client.helper;

(async () =>{ 

/* you can declare your own formula if Data API allow it 

//var volumetricWeightFormula = new Formula("volumetricWeight",  ["h","w","d"] );

//volumetricWeightFormula.applyFieldsValues({h: 12, w: 13, d: 15});
*/

    var formulas = await helper.getAllFormulas(host_client, keypair);

    // just assume the volumetricWeight formula exist, it is set at the portal
    var f1 = formulas["volumetricWeight"].duplicate(); // must use duplicate to create another instance

    // formula Name is not fixed
    f1.applyFieldsValues({h: 10, w: 10, d: 10});

    var f2 = formulas["volumetricWeight"].duplicate();

    f2.applyFieldsValues({h: 20, w: 20, d: 20});

    var projectData = new ProjectData(
        ProjectData.creatWithCurrentTime, // UTC Timestamp, can set manually, eg "2019-05-29T06:00:00"
        "Testing", 
        [
            new Device(
                "AABC1", // Id
                50, // EnergyUsage
                5, // EnergySaved
                10, // Efficiency
                [f1] //formulas, it can be empty array
            ), 
            new Device(
                "AABC2", // Id
                100, // EnergyUsage
                15, // EnergySaved
                15, // Efficiency
                [f2] //formulas
            ), 
        ],
        80.5, // AverageRT
        "101.1212, 112.1133" // Geolocation
    );

    try{
        var response = await besc_client.API.sendProjectData(host_client, keypair, projectData);

        console.log(response);
    }
    catch(apiError){
        // apiError.statusCode - request http status code
        // apiError.error - error message that send back from server
        console.log(apiError.error);
    }

})();
```