# endpoints

## static
* GET /
 * get index.html static file

## api
all api endpoints will be under **/api**

### /api/locations
* GET /api/locations
 * return an array of all locations in format:  
   `[{ name: <STRING>, lng: <STRING>, lat: <STRING> }, ...]`
* POST /api/locations
 * save a single location in format:  
   `{ name: <STRING>, lng: <STRING>, lat: <STRING> }`
 * on success return an empty response with status 200
 * on fail return message with status 400 if invalid data, 500 if server error

### /api/products
* GET /api/products
 * return an array of all prodcuts in format:  
   `[{ ? }, ...]`
* POST /api/products
 * save a single product in format:  
   `{  
name: <STRING>,  
description: <STRING>,  
price: <NUMBER>,  
locationId: <STRING_ID>,  
sellerId: <STRING_ID>,  
imageId: <STRING_ID>  
}`
 * on success return the created product with status 200
 * on fail return message with status 400 if invalid data, 500 if server error

### /api/users
* GET /api/users
 * ?
* POST /api/users
 * ?