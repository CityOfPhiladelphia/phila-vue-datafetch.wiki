### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-datafetch/wiki)

## merging stores

Since phila-vue-datafetch is not a vue project itself, it never runs the code to create a Vuex store itself:

    Vue.use(Vuex);
    new Vuex.Store({
      state: store.state,
      getters: store.getters,
      mutations: store.mutations
    });

The functions in the project, however, do rely on many things being kept in a Vuex store.  What it needs is written out in a store that can be used, but you might want to have things in the store other than what is there.

What you can do is in your own Vue project, create your own store.js with the following imports:

    import Vue from 'vue';
    import Vuex from 'vuex';
    import mergeDeep from './util/merge-deep';
    import philaVueDatafetch from '@cityofphiladelphia/phila-vue-datafetch'
    const pvdStore = philaVueDatafetch.pvdStore

Write a store object with a state, and/or getters, and/or mutations, for example:

    const mb = {
      state: initialState,
      mutations: {
        setCandidates(state, payload) {
          state.candidates = payload;
        },
        setAddressEntered(state, payload) {
          state.addressEntered = payload;
        },
      }
    }

Then use the function mergeDeep to merge your store into the one

    let mergeStore = mergeDeep(pvdStore.store, mb);
    return new Vuex.Store({
      state: mergeStore.state,
      getters: mergeStore.getters,
      mutations: mergeStore.mutations
    });


# The PVD Store

## Functions

functions in pvd, exclusively used by pvd:

* setClickCoords
* setActiveTopic
* setActiveParcelLayer
* setSourceStatus
* setSecondarySourceStatus
* setSourceData
* setSourceDataMore
* createEmptySourceTargets
* clearSourceTargets
* setMapCenter
* setMapZoom - in pvm - leaflet - Map.vue also
* setParcelData
* setGeocodeStatus
* setGeocodeData
* setGeocodeRelated
* setGeocodeInput

functions in pvd, used by pvd and other libraries (mb, pvm, pvc):

* setBasemap - (also called by pvm historicmapcontrol, which is outdated)
* setImagery - (also called by pvm BasemapSelectControl)
* setShouldShowImagery (also called by pvm BasemapToggleControl)
* setLastSearchMethod
* setShouldShowAddressCandidateList - (also called in MapBoard.vue and pvm and pvc)


## Data

data in pvd, exclusively used by pvd:

* clickCoords - only pvd
* lastSearchMethod - pvd only

data in pvd, used by pvd and other libraries (mb, pvm, pvc):

* activeTopic - in MapPanel.vue, pvm, pvc
* activeParcelLayer - in MapPanel.vue
* geocode - in Mapboard.vue, pvm in 2 places, pvc in 3 places

data not even in pvd which is called by pvd functions:

* map - in MapPanel.vue, pvm, pvc
* parcels.dor - in MapPanel.vue and TopicPanel.vue, pvc TabGroup
* sources - markers-mixin of mapboard, all over Tables of pvc
