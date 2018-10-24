### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-datafetch/wiki)

## Initialization

This library can be used as a [plugin](https://vuejs.org/v2/guide/plugins.html) when initializing Vue, by calling the Vue.use() global method.

[Mapboard](https://github.com/CityOfPhiladelphia/mapboard/wiki) for instance, has the following code:

    import philaVueDatafetch from '@cityofphiladelphia/phila-vue-datafetch';
    const controllerMixin = philaVueDatafetch;

    // mix in controller
    Vue.use(controllerMixin, { config, store });

    // mount main vue
    const vm = new Vue({
      el: config.el || '#mapboard',
      render: h => h(Mapboard),
      store
    });

Then, any component in the Vue.js project can call anything from the phila-vue-datafetch library by calling:

  this.$controller.handleMapClick(e)...
  this.$controller.handleSearchFormSubmit()...
