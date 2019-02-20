# Welcome to the phila-vue-datafetch (pvd) wiki!

## What is phila-vue-datafetch ([@philly/vue-datafetch](https://www.npmjs.com/package/@philly/vue-datafetch) in [npmjs.com](https://npmjs.com))?

phila-vue-datafetch (pvd) is a library that can be imported into any Vue.js project, providing a set of functions for
fetching data from web APIs.  It uses specific custom places in the Vuex store for retrived data, mainly:

* sources
* geocode
* parcels

![](https://s3.amazonaws.com/mapboard-images/phila-vue-datafetch/dataSources.JPG)
![](https://s3.amazonaws.com/mapboard-images/phila-vue-datafetch/geocode.JPG)
![](https://s3.amazonaws.com/mapboard-images/phila-vue-datafetch/parcels.JPG)

## Usage

pvd does not run code to initiate a Vue instance or Vuex store.  In a project that USES pvd, you would:

* In package.json add the dependency "@philly/vue-datafetch": "0.0.14", or in index.html add:

        <script src=“//unpkg.com/@philly/vue-datafetch@0.0.14/dist/phila-vue-datafetch.js></script>

* Initiate the Vue instance and Vuex store, import the @philly/vue-datafetch package, and use individual files from it

By integrating pvd into a Vue.js project as a [plugin](https://vuejs.org/v2/guide/plugins.html), all of the functions can be called by any component of the project. See a full explanation in [Initialization](https://github.com/CityOfPhiladelphia/phila-vue-datafetch/wiki/Initialization).

## Example

An example project exists at [pvd-example-app](https://github.com/CityOfPhiladelphia/pvd-example-app) and a live example app exists [here](http://pvd-example-app.s3-website-us-east-1.amazonaws.com/).

## Philadelphia Specific

The functions are currently specific to Philadelphia, because geocoding/data-fetching for Philadelphia is complicated by the fact that there are 2 sets
of parcels:
* Dept. of Records (DOR) parcels
* Phila Water Dept. (PWD) parcels

Click for more general information about [parcels](https://github.com/CityOfPhiladelphia/phila-vue-datafetch/wiki/Parcels).

(It is possible that all functions could be made more generic, or the library could be expanded include a simpler data-fetching system for projects that do not
have to deal with the Philadelphia parcel issue.)

### Controller
After importing the phila-vue-datafetch library, you can call functions in it using the controller.  For example, in any component of your project, you can call:

    this.$controller.HandleMapClick(e)

The functions of the controller call functions in the dataManager and router.

For more info on the controller functions, read [controller.js](https://github.com/CityOfPhiladelphia/phila-vue-datafetch/wiki/controller.js).

### Initialization and Export
The mixin "controllerMixin" is created and exported in [index.js](https://github.com/CityOfPhiladelphia/phila-vue-datafetch/wiki/index.js).

### Data-Manager
The dataManager holds all functions for geocoding and fetching data from APIs.  These functions are not called by components, but only by functions of the controller.

For more info on the dataManager funcitons, read [data-manager.js](https://github.com/CityOfPhiladelphia/phila-vue-datafetch/wiki/data-manager.js).

### Router
The router holds functions for routing a website based on parameters in the url.

For more info on the router functions, read [router.js](https://github.com/CityOfPhiladelphia/phila-vue-datafetch/wiki/router.js)

### Clients
* [base-client.js](https://github.com/CityOfPhiladelphia/phila-vue-datafetch/wiki/base-client.js)
* [http-client.js](https://github.com/CityOfPhiladelphia/phila-vue-datafetch/wiki/http-client.js)
* [esri-client.js](https://github.com/CityOfPhiladelphia/phila-vue-datafetch/wiki/esri-client.js)
* [geocode-client.js](https://github.com/CityOfPhiladelphia/phila-vue-datafetch/wiki/geocode-client.js)

### The Store
phila-vue-datafetch requires using Vuex (https://vuex.vuejs.org/) to create a "store", and it requires that
certain objects are in the store.  See more info [here](https://github.com/CityOfPhiladelphia/phila-vue-datafetch/wiki/store).
