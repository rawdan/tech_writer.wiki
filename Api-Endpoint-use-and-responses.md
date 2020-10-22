## Example use of exposed API endpoints and subsequent response

**The following document will include examples of 2 API endpoints exposed for third party use and examples of their response structure. It will also include recommendations of test use and necessary steps for a desired outcome and an explanation for 2 more Api requests.**

**API** - _Application Process Interface: A set of rules and guides for how to communicate (interface) with a system, in our case via internet connectivity._

**Endpoint** - _in our case an URL where we request a response._

**Index** - _A collection of multiple results pertaining to one common query i.e all users/pokemons_

**Show** - _A singular result extracted from a collection via one discernible identifier i.e a unique id (usually numeric) or name_

**Response Status** - _A parsable standardized response code which correlates to the success of the request i.e 200 success or 504 Gateway Timeout_

**Response body** - _The actual response message, either an error (in case of failure) or a oftentimes a JSON_

For simplicity reasons, we assume that the user has the relevant access keys and permissions to interface with the endpoints. As such we will focus on sample request and subsequent response. 

### Things that we need:

* An existing exposed Api that follows the [REST](https://en.wikipedia.org/wiki/Representational_state_transfer) principle
* A tool for hitting the endpoint i.e [POSTMAN](https://www.postman.com/)

## As an existing application with exposed Api endpoints we shall use the [pokemon api](https://pokeapi.co/)

Note that pokeapi is a consumption-only API — only the HTTP GET method is available on resources.

No authentication is required to access this API, and all resources are fully open and available.

First Request will be to retrieve an index of all resources i.e pokemons. For this we need to: 

`GET https://pokeapi.co/api/v2/pokemon`

See linked [index](https://imgur.com/a/O3uHtYA)


If we wanted to retrieve just 1 resource, instead of a collection, we would keep the action verb and simply 
change the Api endpoint as such:

`GET https://pokeapi.co/api/v2/pokemon/pikachu`

See linked [show](https://imgur.com/a/4IHfSD4)

Retrieval or consumption api endpoints refer to any and all Api endpoints that require no further information or data 
from the requester other than:
* correct api endpoint
* correct action verb ( i.e. GET ) 
* authentication (if applicable) sent via headers with the request 


But what if we want to make changes via an Api call? 

For that we will need: 
* a corresponding Api endpoint which allows said action (i.e to create a resource, say a new User)
* the correct action VERB as defined in the targeted application (i.e. POST -> create or PATCH -> update)
* authentication sent via headers with the request 

A successful request will result in a **200 success** response accompanied by a response body containing the newly created or updated record, depending on request type. 


Usual response bodies for REST Apis' are sent as [JSON](https://en.wikipedia.org/wiki/JSON)
  

`Note: It is easier to exemplify existing Api endpoints using postman (as seen in the first 2 examples) than explaining the theory behind them (as seen with the last 2 examples).`




 