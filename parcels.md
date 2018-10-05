### [Back To Home](https://github.com/CityOfPhiladelphia/phila-vue-datafetch/wiki)

## Parcels

Most real estate property in Philadelphia are represented in the DOR system with a DOR parcel, and in the PWD (Philadelphia Water Dept.) system with a PWD parcel.

For the average property, these 2 parcels are nearly exactly the same size.

Exceptions to this norm include cases such as:
* properties that have different parcel shapes and sizes between the 2 datasets
* properties that have a parcel in the DOR data but not PWD
* properties that have a parcel in the PWD data but not DOR
* properties that have multiple overlapping parcels in DOR

Other possible complications related to geocoding include
* properties that have a DOR parcel, but that parcel does not have an address

phila-vue-datafetch handles all of these complications
