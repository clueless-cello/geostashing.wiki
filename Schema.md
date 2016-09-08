# Database Schema

![Database schema visualized.](http://i.imgur.com/YXQJnso.png)

[Created With WWW SQL Designer](http://ondras.zarovi.cz/sql/demo/)

### user

 * STRING name
 * STRING hash

### location

 * DECIMAL lng
 * DECIMAL lat
 * STRING name

### product

 * FOREIGN_KEY location
 * FOREIGN_KEY seller
 * STRING name
 * FOREIGN_KEY image (if we have time)

### image (if we have time)
 * STRING url

(someone should fill the rest of these in)
### tag
### review
### transaction