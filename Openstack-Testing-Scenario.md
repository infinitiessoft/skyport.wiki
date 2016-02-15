# Environment

* Suse cloud

# User Cases
* Add Server

    request:    
    ````    
curl -si -H"X-Auth-Token:1:admin" -X POST -d '{"server":{"name":"demo","imageRef":"017bec68-05d4-42e8-834a-b3a64ba7341e", "flavorRef":"922faa0a-ae78-499c-a494-bfc6metadata":{"My Server Name":"Apache1"}, "networks":[{"uuid":"ce31c600-7f4c-45f7-8e3b-1b237e52eaa4"}]}}' -H "Content-type: application/json" http://localhost:9999/v2/1/servers
    ````
    response:
    ````

HTTP/1.1 202 Accepted
Server: grizzly/2.3.8
x-compute-request-id: req-c4b32a95-a8c9-4d84-8feb-c284a31387ce
Content-Type: application/json
Date: Fri, 05 Feb 2016 10:57:59 GMT
Content-Length: 331

{
  "server" : {
    "id" : "329d4d1f-1840-4391-a7c3-675473405339",
    "links" : [ {
      "rel" : "self",
      "href" : "http://localhost:9999/v2/1/servers/329d4d1f-1840-4391-a7c3-675473405339"
    }, {
      "rel" : "bookmark",
      "href" : "http://localhost:9999/1/servers/329d4d1f-1840-4391-a7c3-675473405339"
    } ]
  }
}
    ````