# endpoints

## static
* GET /
 * get index.html static file

## api
all api endpoints will be under **/api**

### /api/locations
* GET /api/locations
 * return an array of all geolocations in format:  
   `[{ name: <STRING>, lng: <NUMBER>, lat: <NUMBER> }, ...]`
* POST /api/locations
 * save a single geolocation in format:  
   `{ name: <STRING>, lng: <NUMBER>, lat: <NUMBER> }`