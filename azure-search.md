
const { SearchService } = require('azure-search-client');

const searchEndpointSettings = {
  serviceName: "",
  primaryKey: "",
  index: "",
};

let azureSearch = this.azureSearch = new SearchService(searchEndpointSettings.serviceName, searchEndpointSettings.primaryKey); ;

const resp = await azureSearch.indexes.use(this.searchIndex).search({
    search: `title eq ${term}`,
    searchFields: `title`
  });

let result = resp.result.value;   