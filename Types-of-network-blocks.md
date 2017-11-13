### What do we test for?
ISPs often implement these blocks in various ways:

* Blocking DNS resolution
* Blocking by HTTP Host headers
* Blocking by IP address

### Identifying a block

* No DNS resolution
* Getting an empty response
* An HTTP redirect to a notice regarding the block
* Hijacking the HTTP response itself and serving a block notice