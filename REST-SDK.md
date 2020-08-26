The REST SDK is a collection of of classes that help simplifying web requests.

The main component of the REST SDK is the `RestClient` which allows interaction with a web API through the most common HTTP methods: `GET`, `POST`, `PUT` and `DELETE`.

Methods within the `RestClient` hit the requested API and return a `RestResponse` object in their callback, which indicates whether the call was successful and can provide all the details from the response. These details include, in some cases, objects returned by the API in the form of a JSON document which are automatically deserialized to a [POCO](https://en.wikipedia.org/wiki/Plain_old_CLR_object) by the REST SDK.