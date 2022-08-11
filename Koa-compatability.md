# Features
* app 
    * use()
    * context
        * request
            * url
            * method
            * originalUrl
            * headers
            * params
            * is()
        * response
            * headers
            * status
            * body

# Feature TODO
* app
    * app.context - Expose context prototype.
    * app.on - Add event support.
         * app.on('error) - Add error event support.
         * app.emit
    * context
        * state - Add state.
        * request
            * is() - Add support for patterns.
            * path - Add path.
        * throw/assert() - Add throw HTTP error.
        * path - Alias request path.

## Middleware TODO
* Form Post middleware for parsing `application/x-www-form-urlencoded` & possibly `multipart/form-data`


# Reference
- [KoaJS](https://koajs.com/)
- [KoaJS Context](https://github.com/koajs/koa/blob/master/docs/api/context.md)
- [KoaJS Response](https://github.com/koajs/koa/blob/master/docs/api/response.md)
- [KoaJS Request](https://github.com/koajs/koa/blob/master/docs/api/request.md)
- [KoaJS BodyParser](https://github.com/koajs/bodyparser)
