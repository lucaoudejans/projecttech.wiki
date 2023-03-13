# Structure client / server flow 
The application is made of different pages that are put together with the help of the server. The `server.js` file connects with the client and allows it to request specific pages by asking for certain routes. If the requested route doesn't exist, an error page is displayed.
Because I use the templating engine EJS, my pages are made of `.ejs` files that are put together wit the `<%- include %>` tag.
Eventually in the `server.js` routes can be summoned with `res.render` to show the `.ejs` pages.

## Application structure
* index.js
* static
> * styles.css
> * images
>> * images.jpeg
* view
> * index.ejs
> * result.ejs
> * partials
>> * head.ejs
>> * header.ejs
