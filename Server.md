# endpoints

## static
* GET /
 * get index.html static file

## api
all api endpoints will be under **/api**

### /api/locations
* GET /api/locations
 * return an array of all locations in format:  
   `[{ name: <STRING>, lng: <NUMBER>, lat: <NUMBER> }, ...]`
* POST /api/locations
 * save a single location in format:  
   `{ name: <STRING>, lng: <NUMBER>, lat: <NUMBER> }`
 * on success return an empty response with status 200
 * on fail return message with status 400 if invalid data, 500 if server error

### /api/users
* GET /api/users
 * ?
* POST /api/users
 * ?