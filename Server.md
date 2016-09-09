# endpoints

## static
* GET /
 * get index.html static file

## api
all api endpoints will be under **/api**

### /api/images (session required)
* POST /api/images
 * receives a base64 encoded image
 * on success return an image object in format with status 200
 * on fail return message with status 400 if invalid data, 500 if server error

### /api/products (session required)
* GET /api/products
 * return an array of all products in format:  
   `[{ ? }, ...]`
* POST /api/products
 * save a single product in format:  
   `{  
name: <STRING>,  
description: <STRING>,  
price: <NUMBER>,  
locationId: <STRING_ID> || { lng: <NUMBER>, lat: <NUMBER> },
imageId: <STRING_ID>  
}` (userId is derived from session)
 * on success return the created product with status 200
 * on fail return message with status 400 if invalid data, 500 if server error

### /api/users
* GET /api/users
 * ?
* POST /api/users
 * ?