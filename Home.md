# about wsimport

## changes between jdk 6 and 7

diff: https://github.com/tsurugeek/jax-ws.test.client/commit/ebfa5075eab231b2677cce12aa5973f3576f416f

### changes

* JAX-WS RI 2.1.6 -> 2.2.4-b01
* 7 removes logging
* 7 reseves a MalformedURLException, wraps it in a WebServiceException, and raise it when each constructor is called
* 7 adds several Service constructors

## changes between jdk 7 and 8

diff: https://github.com/tsurugeek/jax-ws.test.client/commit/079aae8f8506c25ebaba079ead8d8b48a2261aca
 
### changes

Same except for methods order.

* JAX-WS RI 2.2.4-b01 -> 2.2.9-b130926.1035

