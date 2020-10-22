## Example use of exposed API endpoints and subsequent response

**The following document will include examples of 3 API endpoints exposed for third party use and examples of their response structure. It will also include recommendations of test use and necessary steps for a desired outcome.**

API - Application Process Interface: A set of rules and guides for how to communicate (interface) with a system, in our case via internet connectivity.
Endpoint - in our case an URL where we request a response.

For simplicity reasons, we assume that the user has the relevant access keys and permissions to interface with the endpoints. As such we will focus on sample request and subsequent response. 

### Things that we need:

* An existing exposed Api that follows the [REST](https://en.wikipedia.org/wiki/Representational_state_transfer) principle
* A tool for hitting the endpoint i.e [POSTMAN](https://www.postman.com/)

## As an existing application with exposed Api endpoints we shall use the [pokemon api](https://pokeapi.co/)

First Request will be to retrieve an index of all resources i.e pokemons. For this we need to GET https://pokeapi.co/api/v2/pokemon
See attached [image](https://imgur.com/a/O3uHtYA)



 