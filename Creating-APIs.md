Creating APIs:

1. Decide on data. What data you want to actually expose to the client.
2. State transitions. What are various states through which API can go through. Typically this translates to CRUD operations. You decide what parameters/values the client sends/gets when performing a operation using an API. For Restful apis this can be POST, GET, PUT, DELETE etc.
3. Select the Media Type (see Internet Media Type) for your API. Will the API return text/plain, text/xml, text/html, application/json or something else.
4. Create Semantic Profile. Basically create a document that allows the developers to understand what the various descriptors actually mean in your design. E.g. "id" field can be an INT, String, UUID etc. 
5. Implement your API using whatever tech stack you work on.
6. Publish API. Basically provide a URL where others can contact your API over the network.

More reading:

1. [Roots of the REST/SOAP Debate](http://www.prescod.net/rest/rest_vs_soap_overview/)
2. [A Web API Design Methodology](http://www.infoq.com/articles/web-api-design-methodology)
3. [Beginners guide to creating a REST API](http://www.andrewhavens.com/posts/20/beginners-guide-to-creating-a-rest-api/)
4. [Learn REST: A Tutorial](http://rest.elkstein.org/)