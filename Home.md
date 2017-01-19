Hello world. Here, we plan aspects of the REST API to ensure consistency between our components' (future) endpoints.

* All our endpoints' controllers should extend from `BP_REST_Controller`, for future compatibility.
* We'll use the JSON-LD standard to implement Schema.org support, for developer compatibility.
* [[Consistency for returned data formatting/naming/etc, as well as request/filtering arguments, should be as identical as possible across all components.|Schema-Consistency]]
* Our first target is the Members and Activity components.
* Fork project and issue pull request if you want to contribute.