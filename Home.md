Hello world. Here, we plan aspects of the REST API to ensure consistency between our components' (future) endpoints.

* All our endpoints' controllers should extend from `BP_REST_Controller`, for future compatibility.
* We'll use the JSON-LD standard to implement Schema.org support, for developer compatibility.
* Our first target is the Activity component.