
# **API_Routes**
This web app uses the following API routes to dynamically update the page to create a single page app feel for the user specific features
# Reviews
> * A logged in user can create/delete their own Reviews, adding/removing it from the list of visible Reviews without causing a refresh/redirect
>> * `POST /api/spot/:id/reviews`
>> * `DELETE /api/reviews/:id`
>> * `PUT /api/reviews/:id`

***

# Spots
> * A logged in user can create/edit/delete spots.
>> * `POST /api/users/:userId/spots`
>> * `PUT /api/spots/:spotsId`
>> * `DELETE /api/spots/:spotsId`

***

# Bookings
> * A logged in user can create/edit/delete bookings
>> * `POST /api/users/:userId/spots/:spotsId/bookings`
>> * `PUT /api/bookings/:bookingsId`
>> * `DELETE /api/bookings/:bookingsId`

***

# Geocoding
[Google Geocoding api](https://developers.google.com/maps/documentation/geocoding/overview?hl=en_US)
> * Convert from latitude and longitude to addresses and back
>> * `https://maps.googleapis.com/maps/api/geocode/json?address=houseNumber+streetName+streetType,
+city+name,+state&key=YOUR_API_KEY`
>> * `https://maps.googleapis.com/maps/api/geocode/json?components=locality:santa+cruz|country:ES
&key=YOUR_API_KEY`
>> * reverse geocoding `https://maps.googleapis.com/maps/api/geocode/json?latlng=40.714224,-73.961452&key=YOUR_API_KEY`
>>> * Components that can be used `postal_code` `country` `route` `locality` `administrative_area`
>>> * returns JSON, inside the JSON there is results which is an array of objects, address_component, formatted_address(can abstract parts of address), geometry(has the latitude and longitude), location_type, viewport(contains the bounds of the address ), place_id, plus_code.

# Places AutoComplete API

