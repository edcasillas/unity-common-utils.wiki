The REST SDK is a collection of of classes that help simplifying web requests in Unity.

The main component of the REST SDK is the `RestClient` which allows interaction with a web API through the most common HTTP methods: `GET`, `POST`, `PUT` and `DELETE`.

Methods within the `RestClient` hit the requested API and return a `RestResponse` object in their callback, which indicates whether the call was successful and can provide all the details from the response. These details include, in some cases, objects returned by the API in the form of a JSON document which are automatically deserialized to a [POCO](https://en.wikipedia.org/wiki/Plain_old_CLR_object) by the REST SDK.

Using the REST SDK, you don't have to worry about the usage of UnityWebRequests, WWW objects or creating coroutines to receive responses, and you can focus on requesting and retrieving the data you want.

# Example of usage
Using the REST SDK requires a little amount of code. In the following example, we'll use it to retrieve the details of a player from an API located at http://www.my-sample-api.com and show the name of the player in a Unity UI text component.

```
public class PlayerData { // Declare the POCO DTO* where the data received by the server will be deserialized.
    public string Name; // Please note fields in the DTO must be fields, not properties with getters and setters. This is a requirement for the JsonUtility to be able to put data into them.
    public int Age;
    // You can have as many fields as necessary here.
}

[RequireComponent(typeof(Text)]
public class PlayerDataDisplay : MonoBehaviour { // A component to be added to a Game Object to retrieve the data from the API and display them in a label. You would normally do something fancier.
    private IRestClient restClient = new RestClient("http://www.my-sample-api.com"); // Declare a field for the REST client. We use it's interface (IRestClient) instead of the implementation (RestClient) as the type of the field so we can extend the functionality of the client in case it's necessary; this will also provide the ability to mock the client for unit tests purposes.

    private void Awake() {
        var label = GetComponent<Text>();
        restClient.Get<PlayerData>("players/1", response => { // Send a request to the API; the full URL to be requested will be http://www.my-sample-api.com/players/1". The second parameter is a callback where the 'response' object is a RestResponse including a Data property, which in this case is of type 'PlayerData' because we specified that in the generic parameter of the 'Get' method.
            if(response.IsSuccess) {
                label.text = $"{response.Data.Name} ({response.Data.Age} years old)";
            }
            else {
                label.text = "ERROR";
            }
        });
    }
}
```
\* You can read more about the DTO pattern here: https://en.wikipedia.org/wiki/Data_transfer_object

The above example assumes the endpoint at http://www.my-sample-api.com/players/1 includes a JSON response like this:

```
{
    "Name" : "John",
    "Age" : 25
}
```