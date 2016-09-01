# endpoints

## static
* GET /
 * get index.html static file

## api
all api endpoints will be under **/api**

### /api/geolocations
* GET /api/geolocations
 * return an array of all geolocations in format:  
   `[{ name: <STRING>, lng: <NUMBER>, lat: <NUMBER> }, ...]`
* POST /api/geolocations
 * save a single geolocation in format:  
   `{ name: <STRING>, lng: <NUMBER>, lat: <NUMBER> }`
 * on success return an empty response with status 200
 * on fail return message with status 400 if invalid data, 500 if server error