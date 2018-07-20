### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-datafetch/wiki)

## data-manager.js

### Functions:

constructor(opts)

activeTopicConfig()

fetchMoreData(dataSourceKey, highestPageRetrieved)

didFetchMoreData(key, secondaryStatus, data)

fetchData()

didFetchData(key, status, data, targetId)

resetData()

resetGeocode()

checkDataSourcesFetched(paths = [])

checkDataSourceReady(key, options, targetId)

assignFeatureIds(features, dataSourceKey, topicId)

evaluateParams(feature, dataSource)
geocode(address)

didGeocode(feature)

getParcelsById(id, parcelLayer)

getParcelsByLatLng(latlng, parcelLayer, fetch)

didGetParcels(error, featureCollection, response, parcelLayer, fetch)

setParcelsInState(parcelLayer, multipleAllowed, feature, featuresSorted)

sortDorParcelFeatures(features)
