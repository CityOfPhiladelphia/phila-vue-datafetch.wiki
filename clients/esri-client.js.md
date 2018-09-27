### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-datafetch/wiki)

## esri-client.js

### Functions

#### fetch

fetch is called if a datasource uses "type: 'esri'".  For example:

    export default {
      id: 'divisions',
      url: 'https://services.arcgis.com/fLeGjb7u4uXqeF9q/arcgis/rest/services/Political_Divisions/FeatureServer/0',
      type: 'esri',
      options: {
        relationship: 'contains',
      },
      success(data) {
        return data;
      },
    };

The function takes the following parameters:

|parameter|description or example|
|---|---|
|feature||
|dataSource||
|dataSourceKey||
