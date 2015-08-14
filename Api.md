## FakeRequest api

```js
/**
 * Replace global.XMLHttpRequest
 */
FakeRequest.mock();

/**
 * Reset FakeRequest state: flush all requests and responses
 */
FakeRequest.reset();


/**
 * return origin XMLHttpRequest and reset state
 */
FakeRequest.restore();

/**
 * Respond to all requests. You can respond before creating requests.
 * @param {Object} response - response data. its own fields of XMLHttpRequest
 */
FakeRequest.respond(response);

/**
 * Respond to specified request. You can respond before creating requests.
 * @param {String|Number|RegExp} to. You can pass request string, request number or request url RegExp.
 * @param {Object} response - response data. its own fields of XMLHttpRequest
 */
FakeRequest.respondTo(to, response);

/**
 * Respond to last request. You can respond before creating requests.
 * @param {Object} response - response data. its own fields of XMLHttpRequest
 */
FakeRequest.respondToLast(response);

/**
 * Get request.
 * @param {Number|String|RegExp} req. You can pass request string, request number or request url RegExp.
 * @returns {Request|Array<Request>}
 */
FakeRequest.get(req);
```

## Request api

```js
/**
 * Respond to request. You should pass XMLHttpRequest properties.
 * load event triggered
 * @param {Object} response
 */
Request.respond(response);

/**
 * Respond to request. You should pass XMLHttpRequest properties.
 * error event triggered
 * @param {Object} response
 */
Request.fail(response);

/**
 * Respond to request. You should pass XMLHttpRequest properties.
 * abort event triggered
 * @param {Object} response
 */
Request.abort(response);

/**
 * Returns true, if request has already response
 * @returns {Boolean}
 */
Request.responded;

/**
 * Returns serialized GET params
 * @returns {Object}
 */
Request.query;

/**
 * Returns GET params
 * @returns {String}
 */
Request.queryString;

/**
 * Returns origin url
 * @returns {String}
 */
Request.url;

/**
 * Returns origin domain
 * @returns {String}
 */
Request.domain;

/**
 * Returns origin host
 * @returns {String}
 */
Request.host;

/**
 * Returns request body
 * @returns {Object|*}
 */
Request.body;

/**
 * Returns true if request is aborted
 * @returns {Boolean}
 */
Request.aborted;

/**
 * returns URIjs instance on origin url
 * @returns {URIjs}
 */
Request.uri;
```