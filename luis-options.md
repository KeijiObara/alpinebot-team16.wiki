const luisApplication = {
    applicationId: luisConfig.appId,
    endpointKey: luisConfig.subscriptionKey || luisConfig.authoringKey,
    azureRegion: luisConfig.region
};

let luisRecognizer = new LuisRecognizer(luisApplication, luisPredictionOptions, true);