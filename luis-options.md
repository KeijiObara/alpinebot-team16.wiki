```
const luisApplication = {
    applicationId: luisConfig.appId,
    endpointKey: luisConfig.subscriptionKey || luisConfig.authoringKey,
    azureRegion: luisConfig.region
};

const luisPredictionOptions = {
    includeAllIntents: true,
    log: true,
    staging: false
};

let luisRecognizer = new LuisRecognizer(luisApplication, luisPredictionOptions, true);
```