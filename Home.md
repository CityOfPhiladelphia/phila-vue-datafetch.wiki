# Welcome to the phila-vue-datafetch wiki!

## What is phila-vue-datafetch?

phila-vue-datafetch is a library that can be imported into any Vue.js project, providing a set of functions for
geocoding addresses and fetching data from APIs.

Integrating it into a Vue.js project should be fairly easy - all of the library was originally part of the Vue.js library [Mapboard](https://github.com/CityOfPhiladelphia/mapboard/wiki), and new projects that use the functions could follow the Mapboard system as
explained in [Initialization](https://github.com/CityOfPhiladelphia/phila-vue-datafetch/wiki/Initialization).

The functions are currently specific to Philadelphia, because geocoding/data-fetching for Philadelphia is complicated by the fact that there are 2 sets
of parcels (DOR parcels and Water Dept. parcels).  Click for more general information about [parcels](https://github.com/CityOfPhiladelphia/phila-vue-datafetch/wiki/Parcels).

(It is possible that all functions could be made more generic, or the library could be expanded include a simpler data-fetching system for projects that do not
have to deal with the Philadelphia parcel issue.)

* [index.js](https://github.com/CityOfPhiladelphia/phila-vue-datafetch/wiki/index.js)
* [controller.js](https://github.com/CityOfPhiladelphia/phila-vue-datafetch/wiki/controller.js)
* [data-manager.js](https://github.com/CityOfPhiladelphia/phila-vue-datafetch/wiki/data-manager.js)
* [router.js](https://github.com/CityOfPhiladelphia/phila-vue-datafetch/wiki/router.js)

### Clients
* [base-client.js](https://github.com/CityOfPhiladelphia/phila-vue-datafetch/wiki/base-client.js)
* [http-client.js](https://github.com/CityOfPhiladelphia/phila-vue-datafetch/wiki/http-client.js)
* [esri-client.js](https://github.com/CityOfPhiladelphia/phila-vue-datafetch/wiki/esri-client.js)
* [geocode-client.js](https://github.com/CityOfPhiladelphia/phila-vue-datafetch/wiki/geocode-client.js)
