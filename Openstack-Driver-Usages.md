#Table of contents

- [Environment](#environment)
- [Usages](#usages)
    - [Versions](#versions)
        - [List Versions](#list-versions)
        - [Get Versions](#get-version)
    - [Servers](#servers)
        - [Add Server](#add-server)
        - [List Servers](#list-servers)
        - [List Servers Detail](#list-servers-detail)
        - [Get Server](#get-server)
        - [Update Server(not implemented yet)](#update-server)
        - [Remove Server](#remove-server)
    - [Server Actions](#server-actions)
        - [Start Server](#start-server)
        - [Stop Server](#stop-server)
        - [Hard Reboot Server](#hard-reboot-server)
        - [Resize Server(not testing yet)](#resize-server)
        - [Create Image](#create-image)
    - [Server Ips](#server-ips)
        - [List Server Ips](#list-server-ips)
        - [Get Server Ips](#get-server-ips)
    - [Server Volume attachments](#server-volume-attachments)
        - [List Server Volume attachments](#list-server-volume-attachments)
        - [Get Server Volume attachment](#get-server-volume-attachment)
        - [Attach Server Volume attachment](#attach-server-volume-attachment)
        - [Detach Server Volume attachment](#detach-server-volume-attachment)
    - [Server Metadata](#server-metadata)
        - [List Server Metadata](#list-server-metadata)
        - [Get Server Metadata](#get-server-metadata)
        - [Create Server Metadata Items](#create-server-metadata-items)
        - [Update Server Metadata Items](#update-server-metadata-items)
        - [Create Server Metadata Item](#create-server-metadata-item)
        - [Remove Server Metadata Item](#remove-server-metadata-item)
    - [Flavors](#flavors)
        - [List Flavors](#list-flavors)
        - [Get Flavor](#get-flavor)
    - [Images](#images)
        - [List Images](#list-images)
        - [List Images Detail](#list-images-detail)
        - [Get Image](#get-image)
        - [Remove Image](#remove-image)
    - [Image Metadata](#image-metadata)
        - [List Image Metadata](#list-image-metadata)
        - [Get Image Metadata](#get-image-metadata)
        - [Create Image Metadata Items](#create-image-metadata-items)
        - [Update Image Metadata Items](#update-image-metadata-items)
        - [Create Image Metadata Item](#create-image-metadata-item)
        - [Remove Image Metadata Item](#remove-image-metadata-item)
    - [Limits](#limits)
        - [List Limits](#list-limits)
    - [Availability Zone](#availability-zone)
        - [List Availability Zone](#list-availability-zone)
        - [List Availability Zone Detail](#list-availability-zone-detail)
    - [Volume](#volumes)
        - [Add Volume](#add-volume)
        - [List Volumes](#list-volumes)
        - [List Volumes Detail](#list-volumes-detail)
        - [Get Volume](#get-volume)
        - [Remove Volume](#remove-volume)
    - [Snapshot](#snapshots)
        - [Add Snapshot](#add-snapshot)
        - [List Snapshots](#list-snapshots)
        - [List Snapshots Detail](#list-snapshots-detail)
        - [Get Snapshot](#get-snapshot)
        - [Remove Snapshot](#remove-snapshot)

# Environment

* Suse cloud

# Usages

## Versions

### List Versions
command:    
```json   
curl -si -H"X-Auth-Token:1:admin" -X GET -H "Content-type: application/json" http://localhost:9999/
```
response:
```json
HTTP/1.1 200 OK
Server: grizzly/2.3.8
x-compute-request-id: req-eb195187-8646-4fa9-8994-a273fc32d203
Content-Type: application/json
Date: Fri, 19 Feb 2016 02:38:25 GMT
Content-Length: 204

{
  "versions" : [ {
    "id" : "v2.0",
    "status" : "CURRENT",
    "updated" : "2011-01-21T11:33:21Z",
    "links" : [ {
      "rel" : "self",
      "href" : "http://localhost:9999/v2/"
    } ]
  } ]
}
```

### Get Version
command:    
```json   
curl -si -H"X-Auth-Token:1:admin" -X GET -H "Content-type: application/json" http://localhost:9999/v2/
```
response:
```json
HTTP/1.1 200 OK
Server: grizzly/2.3.8
x-compute-request-id: req-07b85a38-cfac-4eb3-ae88-297ca2dfeefd
Content-Type: application/json
Date: Fri, 19 Feb 2016 02:41:00 GMT
Content-Length: 442

{
  "version" : {
    "id" : "v2.0",
    "status" : "CURRENT",
    "updated" : "2011-01-21T11:33:21Z",
    "links" : [ {
      "rel" : "self",
      "href" : "http://localhost:9999/v2/"
    }, {
      "rel" : "describedby",
      "href" : "http://doc.openstack.org/",
      "type" : "text/html"
    } ],
    "media-types" : [ {
      "base" : "application/json",
      "type" : "application/vnd.openstack.compute+json;version=2"
    } ]
  }
}
```

## Servers

### Add Server
command:    
```json   
curl -si -H "X-Auth-Token:1:admin" -X POST -d '{"server":{"name":"demo","imageRef":"017bec68-05d4-42e8-834a-b3a64ba7341e","flavorRef":"922faa0a-ae78-499c-a494-bfc6e2c26a00","metadata":{"My Server Name":"Apache1"}, "networks":[{"uuid":"ce31c600-7f4c-45f7-8e3b-1b237e52eaa4"}]}}' -H "Content-type: application/json" http://localhost:9999/v2/1/servers
```
response:
```json
HTTP/1.1 202 Accepted
Server: grizzly/2.3.8
x-compute-request-id: req-2aaea3d0-5526-47ae-ac76-ec2e0db7f881
Content-Type: application/json
Date: Mon, 15 Feb 2016 03:12:45 GMT
Content-Length: 331

{
  "server" : {
    "id" : "aeb5c8ed-3398-4349-9f7a-a7fd02f4d868",
    "links" : [ {
      "rel" : "self",
      "href" : "http://localhost:9999/v2/1/servers/aeb5c8ed-3398-4349-9f7a-a7fd02f4d868"
    }, {
      "rel" : "bookmark",
      "href" : "http://localhost:9999/1/servers/aeb5c8ed-3398-4349-9f7a-a7fd02f4d868"
    } ]
  }
}
```

### List Servers
command:    
```json
curl -si -H"X-Auth-Token:1:admin" -X GET -H "Content-type: application/json" http://localhost:9999/v2/1/servers
```
response:
```json
HTTP/1.1 200 OK
Server: grizzly/2.3.8
x-compute-request-id: req-56af7e16-e7a7-4670-82cd-8e3b9569d72c
Content-Type: application/json
Date: Mon, 15 Feb 2016 02:44:05 GMT
Content-Length: 709

{
  "servers" : [ {
    "id" : "94ca9931-8517-4eb7-9ce2-5ad777ec9d64",
    "name" : "cfcutirmwqy",
    "links" : [ {
      "rel" : "self",
      "href" : "http://localhost:9999/v2/1/servers/94ca9931-8517-4eb7-9ce2-5ad777ec9d64"
    }, {
      "rel" : "bookmark",
      "href" : "http://localhost:9999/1/servers/94ca9931-8517-4eb7-9ce2-5ad777ec9d64"
    } ]
  }, {
    "id" : "f2f5ca29-6c6d-4241-ab05-cc631da2486e",
    "name" : "3TLTCrryMQiM",
    "links" : [ {
      "rel" : "self",
      "href" : "http://localhost:9999/v2/1/servers/f2f5ca29-6c6d-4241-ab05-cc631da2486e"
    }, {
      "rel" : "bookmark",
      "href" : "http://localhost:9999/1/servers/f2f5ca29-6c6d-4241-ab05-cc631da2486e"
    } ]
  } ]
}
```

### List Servers Detail
command:    
```json
curl -si -H"X-Auth-Token:1:admin" -X GET -H "Content-type: application/json" http://localhost:9999/v2/1/servers/detail
```
response:
```json
HTTP/1.1 200 OK
Server: grizzly/2.3.8
x-compute-request-id: req-dc641111-f9a7-4b30-bfbd-bfe70ccb5633
Content-Type: application/json
Date: Thu, 18 Feb 2016 10:30:04 GMT
Content-Length: 3051

{
  "servers" : [ {
    "id" : "94ca9931-8517-4eb7-9ce2-5ad777ec9d64",
    "name" : "cfcutirmwqy",
    "addresses" : {
      "addresses" : {
        "floating" : [ {
          "version" : 4,
          "addr" : "192.168.126.172"
        } ],
        "fixed" : [ {
          "version" : 4,
          "addr" : "192.168.123.66"
        } ]
      }
    },
    "links" : [ {
      "rel" : "self",
      "href" : "http://localhost:9999/v2/1/servers/94ca9931-8517-4eb7-9ce2-5ad777ec9d64"
    }, {
      "rel" : "bookmark",
      "href" : "http://localhost:9999/1/servers/94ca9931-8517-4eb7-9ce2-5ad777ec9d64"
    } ],
    "image" : {
      "id" : "b1222a92-3bb1-4065-a9ca-cd11caef568f",
      "links" : [ {
        "rel" : "bookmark",
        "href" : "http://localhost:9999/1/images/b1222a92-3bb1-4065-a9ca-cd11caef568f"
      } ]
    },
    "flavor" : {
      "id" : "1664db0d-c5e1-4480-be72-6b24d5280f3e",
      "links" : [ {
        "rel" : "bookmark",
        "href" : "http://localhost:9999/1/flavors/1664db0d-c5e1-4480-be72-6b24d5280f3e"
      } ]
    },
    "accessIPv4" : "192.168.126.172",
    "accessIPv6" : "",
    "status" : "ACTIVE",
    "progress" : 0,
    "fault" : null,
    "hostId" : "",
    "updated" : "2016-02-18T18:30:04Z",
    "created" : "2016-01-22T08:49:01Z",
    "metadata" : {
      "host" : "9df08b69043efd9f65a52b7302a4a640e4187700bc9aeb056df76f5d"
    },
    "uuid" : null,
    "adminPass" : null,
    "tenant_id" : "7fb44a8ffc6e419497d94b8b2c13fee5"
  }, {
    "id" : "f2f5ca29-6c6d-4241-ab05-cc631da2486e",
    "name" : "3TLTCrryMQiM",
    "addresses" : {
      "addresses" : {
        "floating" : [ {
          "version" : 4,
          "addr" : "192.168.126.170"
        } ],
        "fixed" : [ {
          "version" : 4,
          "addr" : "192.168.123.64"
        } ]
      }
    },
    "links" : [ {
      "rel" : "self",
      "href" : "http://localhost:9999/v2/1/servers/f2f5ca29-6c6d-4241-ab05-cc631da2486e"
    }, {
      "rel" : "bookmark",
      "href" : "http://localhost:9999/1/servers/f2f5ca29-6c6d-4241-ab05-cc631da2486e"
    } ],
    "image" : {
      "id" : "b1222a92-3bb1-4065-a9ca-cd11caef568f",
      "links" : [ {
        "rel" : "bookmark",
        "href" : "http://localhost:9999/1/images/b1222a92-3bb1-4065-a9ca-cd11caef568f"
      } ]
    },
    "flavor" : {
      "id" : "922faa0a-ae78-499c-a494-bfc6e2c26a00",
      "links" : [ {
        "rel" : "bookmark",
        "href" : "http://localhost:9999/1/flavors/922faa0a-ae78-499c-a494-bfc6e2c26a00"
      } ]
    },
    "accessIPv4" : "192.168.126.170",
    "accessIPv6" : "",
    "status" : "ACTIVE",
    "progress" : 0,
    "fault" : null,
    "hostId" : "",
    "updated" : "2016-02-18T18:30:04Z",
    "created" : "2015-12-09T05:37:39Z",
    "metadata" : {
      "host" : "9df08b69043efd9f65a52b7302a4a640e4187700bc9aeb056df76f5d",
      "description" : "{CloudFusion:3TLTCrryMQiMxvrXfEwXs-} {uuid:af470814-4e4f-43f7-ab72-686b5a9893eb}"
    },
    "uuid" : null,
    "adminPass" : null,
    "tenant_id" : "7fb44a8ffc6e419497d94b8b2c13fee5"
  } ]
}
```

### Get Server
command:    
```json
curl -si -H"X-Auth-Token:1:admin" -X GET -H "Content-type: application/json" http://localhost:9999/v2/1/servers/94ca9931-8517-4eb7-9ce2-5ad777ec9d64
```
response:
```json
HTTP/1.1 200 OK
Server: grizzly/2.3.8
x-compute-request-id: req-2a5e4230-485b-4eca-b660-97873e0b523c
Content-Type: application/json
Date: Mon, 15 Feb 2016 02:49:33 GMT
Content-Length: 1560

{
  "server" : {
    "id" : "94ca9931-8517-4eb7-9ce2-5ad777ec9d64",
    "name" : "cfcutirmwqy",
    "addresses" : {
      "addresses" : {
        "private" : [ {
          "version" : 4,
          "addr" : "192.168.126.172"
        }, {
          "version" : 4,
          "addr" : "192.168.123.66"
        } ]
      }
    },
    "links" : [ {
      "rel" : "self",
      "href" : "http://localhost:9999/v2/1/servers/94ca9931-8517-4eb7-9ce2-5ad777ec9d64"
    }, {
      "rel" : "bookmark",
      "href" : "http://localhost:9999/1/servers/94ca9931-8517-4eb7-9ce2-5ad777ec9d64"
    } ],
    "image" : {
      "id" : "b1222a92-3bb1-4065-a9ca-cd11caef568f",
      "links" : [ {
        "rel" : "bookmark",
        "href" : "http://localhost:9999/1/images/b1222a92-3bb1-4065-a9ca-cd11caef568f"
      } ]
    },
    "flavor" : {
      "id" : "1664db0d-c5e1-4480-be72-6b24d5280f3e",
      "links" : [ {
        "rel" : "bookmark",
        "href" : "http://localhost:9999/1/flavors/1664db0d-c5e1-4480-be72-6b24d5280f3e"
      } ]
    },
    "accessIPv4" : "192.168.126.172",
    "accessIPv6" : "",
    "status" : "ACTIVE",
    "progress" : 0,
    "fault" : null,
    "hostId" : "",
    "updated" : "2016-02-15T10:49:33Z",
    "created" : "2016-01-22T08:49:01Z",
    "metadata" : {
      "host" : "9df08b69043efd9f65a52b7302a4a640e4187700bc9aeb056df76f5d",
      "description" : "{CloudFusion:3TM-tS-FtMyv3XC8jjVW4-} {uuid:680301a9-1df3-4234-a1fa-9bfe39f485c0}"
    },
    "uuid" : null,
    "adminPass" : null,
    "tenant_id" : "7fb44a8ffc6e419497d94b8b2c13fee5"
  }
}
```

### Update Server
command:    
```json    
curl -si -H "X-Auth-Token:1:admin" -X PUT -d '{"server":{"name":"demo2","flavorRef":"1664db0d-c5e1-4480-be72-6b24d5280f3e","metadata":{"My Server Name":"demo"}}}' -H "Conten-type: application/json" http://localhost:9999/v2/1/servers/aeb5c8ed-3398-4349-9f7a-a7fd02f4d868
```
response:
```json
HTTP/1.1 501 Not Implemented
Server: grizzly/2.3.8
x-compute-request-id: req-e9d09f11-300a-44ab-b02d-5bab82a20d7a
Content-Type: application/json
Date: Mon, 15 Feb 2016 03:30:48 GMT
Connection: close
Content-Length: 43

update instance command not implemented yet
```

### Remove Server
command:    
```json    
curl -si -H "X-Auth-Token:1:admin" -X DELETE -H "Content-type: application/json" http://localhost:9999/v2/1/servers/aeb5c8ed-3398-4349-9f7a-a7fd02f4d868
```
response:
```json
HTTP/1.1 204 No Content
Server: grizzly/2.3.8
x-compute-request-id: req-5d78e44d-4599-46a1-9f8e-423457300f09
Date: Mon, 15 Feb 2016 03:43:38 GMT
```

## Server Actions

### Start Server
command:    
```json    
curl -si -H"X-Auth-Token:1:admin" -X POST -d '{"os-start":null}' -H "Content-type: application/json" http://localhost:9999/v2/1/servers/f2f5ca29-6c6d-4241-ab05-cc631da2486e/action
```
response:
```json
HTTP/1.1 202 Accepted
Server: grizzly/2.3.8
x-compute-request-id: req-a13a2154-583d-4482-9674-535c82572887
Date: Mon, 15 Feb 2016 08:51:55 GMT
Content-Length: 0
```

### Stop Server
command:    
```json    
curl -si -H"X-Auth-Token:1:admin" -X POST -d '{"os-stop":null}' -H "Content-type: application/json" http://localhost:9999/v2/1/servers/f2f5ca29-6c6d-4241-ab05-cc631da2486e/action
```
response:
```json
HTTP/1.1 202 Accepted
Server: grizzly/2.3.8
x-compute-request-id: req-a13a2154-583d-4482-9674-535c82572887
Date: Mon, 15 Feb 2016 08:51:55 GMT
Content-Length: 0
```

### Hard Reboot Server
command:    
```json    
curl -si -H"X-Auth-Token:1:admin" -X POST -d '{"reboot":{"type":"HARD"}}' -H "Content-type: application/json" http://localhost:9999/v2/1/servers/f2f5ca29-6c6d-4241-ab05-cc631da2486e/action
```
response:
```json
HTTP/1.1 202 Accepted
Server: grizzly/2.3.8
x-compute-request-id: req-a912df81-ad48-4acd-9363-d228a7b0bced
Date: Mon, 15 Feb 2016 09:04:25 GMT
Content-Length: 0
```

### Resize Server
command:    
```json    
curl -si -H"X-Auth-Token:1:admin" -X POST -d '{"reboot":{"type":"HARD"}}' -H "Content-type: application/json" http://localhost:9999/v2/1/servers/f2f5ca29-6c6d-4241-ab05-cc631da2486e/action
```
response:
```json
HTTP/1.1 202 Accepted
Server: grizzly/2.3.8
x-compute-request-id: req-a912df81-ad48-4acd-9363-d228a7b0bced
Date: Mon, 15 Feb 2016 09:04:25 GMT
Content-Length: 0
```

### Create Image
command:    
```json    
curl -si -H"X-Auth-Token:1:admin" -X POST -d '{"createImage":{"name":"foo-image","metadata":{"meta_var":"meta_val"}}}' -H "Content-type: application/json" http://localhost:9999/v2/1/servers/f2f5ca29-6c6d-4241-ab05-cc631da2486e/action
```
response:
```json
HTTP/1.1 202 Accepted
Server: grizzly/2.3.8
x-compute-request-id: req-cde9a60b-edcb-40e0-9d32-f83d898c5987
Date: Mon, 15 Feb 2016 09:17:25 GMT
Content-Length: 0
```

## Server Ips

### List Server Ips
command:    
```json    
curl -si -H"X-Auth-Token:1:admin" -X GET -H "Content-type: application/json" http://localhost:9999/v2/1/servers/94ca9931-8517-4eb7-9ce2-5ad777ec9d64/ips
```
response:
```json
HTTP/1.1 200 OK
Server: grizzly/2.3.8
x-compute-request-id: req-3d3bde12-8d96-4b2e-9e33-479fe1165de2
Content-Type: application/json
Date: Thu, 18 Feb 2016 09:15:27 GMT
Content-Length: 169

{
  "addresses" : {
    "private" : [ {
      "version" : 4,
      "addr" : "192.168.123.66"
    }, {
      "version" : 4,
      "addr" : "192.168.126.172"
    } ]
  }
}
```

### Get Server Ips
command:    
```json    
curl -si -H"X-Auth-Token:1:admin" -X GET -H "Content-type: application/json" http://localhost:9999/v2/1/servers/94ca9931-8517-4eb7-9ce2-5ad777ec9d64/ips/private
```
response:
```json
HTTP/1.1 200 OK
Server: grizzly/2.3.8
x-compute-request-id: req-6249d5c3-961f-44c9-acc1-3cea9654028c
Content-Type: application/json
Date: Thu, 18 Feb 2016 09:23:09 GMT
Content-Length: 133

{
  "private" : [ {
    "version" : 4,
    "addr" : "192.168.126.172"
  }, {
    "version" : 4,
    "addr" : "192.168.123.66"
  } ]
}
```

## Server Volume Attachments

### List Server Volume Attachments
command:    
```json    
curl -si -H"X-Auth-Token:1:admin" -X GET -H "Content-type: application/json" http://localhost:9999/v2/1/servers/94ca9931-8517-4eb7-9ce2-5ad777ec9d64/os-volume_attachments
```
response:
```json
HTTP/1.1 200 OK
Server: grizzly/2.3.8
x-compute-request-id: req-dc1820f1-e75f-4765-bab7-f3a43675c29e
Content-Type: application/json
Date: Fri, 19 Feb 2016 11:29:39 GMT
Content-Length: 228

{
  "volumeAttachments" : [ {
    "id" : "f33a5c03-910d-47a6-af99-e8534853792c",
    "volumeId" : "f33a5c03-910d-47a6-af99-e8534853792c",
    "serverId" : "94ca9931-8517-4eb7-9ce2-5ad777ec9d64",
    "device" : "/dev/vdc"
  } ]
}
```

### Get Server Volume Attachment
command:    
```json    
curl -si -H"X-Auth-Token:1:admin" -X GET -H "Content-type: application/json" http://localhost:9999/v2/1/servers/94ca9931-8517-4eb7-9ce2-5ad777ec9d64/os-volume_attachments/f3a5c03-910d-47a6-af99-e8534853792c
```
response:
```json
HTTP/1.1 200 OK
Server: grizzly/2.3.8
x-compute-request-id: req-a8b2cd42-98ac-4968-aada-316e594fe78a
Content-Type: application/json
Date: Tue, 23 Feb 2016 02:12:02 GMT
Content-Length: 223

{
  "volumeAttachment" : {
    "id" : "f33a5c03-910d-47a6-af99-e8534853792c",
    "volumeId" : "f33a5c03-910d-47a6-af99-e8534853792c",
    "serverId" : "94ca9931-8517-4eb7-9ce2-5ad777ec9d64",
    "device" : "/dev/vdc"
  }
}
```

### Attach Server Volume Attachment
command:    
```json    
curl -si -H"X-Auth-Token:1:admin" -X POST -H "Content-type: application/json"  -d '{"volumeAttachment": { "volumeId": "f33a5c03-910d-47a6-af99-e8534853792c", "device": "/dev/vdd"}}' http://localhost:9999/v2/1/servers/94ca9931-8517-4eb7-9ce2-5ad777ec9d64/os-volume_attachments/
```
response:
```json
HTTP/1.1 200 OK
Server: grizzly/2.3.8
x-compute-request-id: req-60266cc7-15ab-42b6-bc6c-97ae8dfc1161
Content-Type: application/json
Date: Tue, 23 Feb 2016 03:46:22 GMT
Content-Length: 223

{
  "volumeAttachment" : {
    "id" : "f33a5c03-910d-47a6-af99-e8534853792c",
    "volumeId" : "f33a5c03-910d-47a6-af99-e8534853792c",
    "serverId" : "94ca9931-8517-4eb7-9ce2-5ad777ec9d64",
    "device" : "/dev/vdd"
  }
}
```

### Detach Server Volume Attachment
command:    
```json    
curl -si -H"X-Auth-Token:1:admin" -X DELETE -H "Content-type: application/json" http://localhost:9999/v2/1/servers/94ca9931-8517-4eb7-9ce2-5ad777ec9d64/os-volume_attachments/f33a5c03-910d-47a6-af99-e8534853792c
```
response:
```json
HTTP/1.1 202 Accepted
Server: grizzly/2.3.8
x-compute-request-id: req-05ad2850-d92e-4a79-90d7-75a0d28bc4e3
Date: Tue, 23 Feb 2016 03:45:11 GMT
Content-Length: 0
```

## Server Metadata

### List Server Metadata
command:    
```json    
curl -si -H"X-Auth-Token:1:admin" -X GET -H "Content-type: application/json" http://localhost:9999/v2/1/servers/94ca9931-8517-4eb7-9ce2-5ad777ec9d64/metadata
```
response:
```json
HTTP/1.1 200 OK
Server: grizzly/2.3.8
x-compute-request-id: req-ba0840be-9f39-4092-bfc6-9582f2725a30
Content-Type: application/json
Date: Thu, 18 Feb 2016 09:45:09 GMT
Content-Length: 200

{
  "metadata" : {
    "host" : "9df08b69043efd9f65a52b7302a4a640e4187700bc9aeb056df76f5d",
    "description" : "{CloudFusion:3TM-tS-FtMyv3XC8jjVW4-} {uuid:680301a9-1df3-4234-a1fa-9bfe39f485c0}"
  }
}
```

### Get Server Metadata
command:    
```json    
curl -si -H"X-Auth-Token:1:admin" -X GET -H "Content-type: application/json" http://localhost:9999/v2/1/servers/94ca9931-8517-4eb7-9ce2-5ad777ec9d64/metadata/host
```
response:
```json
HTTP/1.1 200 OK
Server: grizzly/2.3.8
x-compute-request-id: req-02c1966f-cf38-4bd1-bf1e-f6e6ddebe7d2
Content-Type: application/json
Date: Thu, 18 Feb 2016 11:05:56 GMT
Content-Length: 92

{
  "meta" : {
    "host" : "9df08b69043efd9f65a52b7302a4a640e4187700bc9aeb056df76f5d"
  }
}
```

### Create Server Metadata Items
command:    
```json    
curl -si -H"X-Auth-Token:1:admin" -X PUT -H "Content-type: application/json" http://localhost:9999/v2/1/servers/94ca9931-8517-4eb7-9ce2-5ad777ec9d64/metadata/ -d '{"metadata":{"foo":"FOO VALUE"}}'
```
response:
```json
HTTP/1.1 200 OK
Server: grizzly/2.3.8
x-compute-request-id: req-01019835-acd7-45de-aa78-4347c20ede97
Content-Type: application/json
Date: Thu, 18 Feb 2016 10:02:44 GMT
Content-Length: 48

{
  "metadata" : {
    "foo" : "FOO VALUE"
  }
}
```

### Update Server Metadata Items
command:    
```json    
curl -si -H"X-Auth-Token:1:admin" -X POST -H "Content-type: application/json" http://localhost:9999/v2/1/servers/94ca9931-8517-4eb7-9ce2-5ad777ec9d64/metadata/ -d '{"metadata":{"foo":"FOO VALUE2"}}'
```
response:
```json
HTTP/1.1 200 OK
Server: grizzly/2.3.8
x-compute-request-id: req-7cab450e-8180-4329-88d9-a3e4a92e6770
Content-Type: application/json
Date: Thu, 18 Feb 2016 10:08:09 GMT
Content-Length: 122

{
  "metadata" : {
    "host" : "9df08b69043efd9f65a52b7302a4a640e4187700bc9aeb056df76f5d",
    "foo" : "FOO VALUE2"
  }
}
```

### Create Server Metadata Item
command:    
```json    
curl -si -H"X-Auth-Token:$TOKEN" -X PUT -H "Content-type: application/json" http://192.168.0.96:8774/v2/0d284d59ec704b1690d70c773c4e16bc/servers/1979d9a1-aa54-4a5e-bd7a83b7d3/metadata/foo2 -d '{"meta":{"foo2":"FOO VALUE2"}}'
```
response:
```json
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 32
X-Compute-Request-Id: req-04cde09f-7ae7-4a5f-a2b2-c596eaefc238
Date: Thu, 18 Feb 2016 10:05:08 GMT

{"meta": {"foo2": "FOO VALUE2"}}
```

### Remove Server Metadata Item
command:    
```json    
curl -si -H"X-Auth-Token:1:admin" -X DELETE -H "Content-type: application/json" http://localhost:9999/v2/1/servers/94ca9931-8517-4eb7-9ce2-5ad777ec9d64/metadata/foo
```
response:
```json
HTTP/1.1 204 No Content
Server: grizzly/2.3.8
x-compute-request-id: req-6dc526a5-495e-4602-a23c-90be95bb0b8e
Date: Thu, 18 Feb 2016 10:15:58 GMT
```

## Flavors

### List Flavors
command:    
```json    
curl -si -H"X-Auth-Token:1:admin" -X GET -H "Content-type: application/json" http://localhost:9999/v2/1/flavors
```
response:
```json
HTTP/1.1 200 OK
Server: grizzly/2.3.8
x-compute-request-id: req-36868b63-9022-4a99-af9f-8d48ab3675af
Content-Type: application/json
Date: Mon, 15 Feb 2016 03:48:49 GMT
Content-Length: 701

{
  "flavors" : [ {
    "id" : "1664db0d-c5e1-4480-be72-6b24d5280f3e",
    "name" : "m1.small",
    "links" : [ {
      "rel" : "self",
      "href" : "http://localhost:9999/v2/1/flavors/1664db0d-c5e1-4480-be72-6b24d5280f3e"
    }, {
      "rel" : "bookmark",
      "href" : "http://localhost:9999/1/flavors/1664db0d-c5e1-4480-be72-6b24d5280f3e"
    } ]
  }, {
    "id" : "922faa0a-ae78-499c-a494-bfc6e2c26a00",
    "name" : "m1.tiny",
    "links" : [ {
      "rel" : "self",
      "href" : "http://localhost:9999/v2/1/flavors/922faa0a-ae78-499c-a494-bfc6e2c26a00"
    }, {
      "rel" : "bookmark",
      "href" : "http://localhost:9999/1/flavors/922faa0a-ae78-499c-a494-bfc6e2c26a00"
    } ]
  } ]
}
```

### Get Flavor
command:    
```json    
curl -si -H"X-Auth-Token:1:admin" -X GET -H "Content-type: application/json" http://localhost:9999/v2/1/flavors/1664db0d-c5e1-4480-be72-6b24d5280f3e
```
response:
```json
HTTP/1.1 200 OK
Server: grizzly/2.3.8
x-compute-request-id: req-57d7d52b-c8d2-4011-9fa0-0f37cbbe664a
Content-Type: application/json
Date: Mon, 15 Feb 2016 03:52:08 GMT
Content-Length: 407

{
  "flavor" : {
    "id" : "1664db0d-c5e1-4480-be72-6b24d5280f3e",
    "name" : "m1.small",
    "ram" : 1024,
    "disk" : 0,
    "vcpus" : 1,
    "links" : [ {
      "rel" : "self",
      "href" : "http://localhost:9999/v2/1/flavors/1664db0d-c5e1-4480-be72-6b24d5280f3e"
    }, {
      "rel" : "bookmark",
      "href" : "http://localhost:9999/1/flavors/1664db0d-c5e1-4480-be72-6b24d5280f3e"
    } ]
  }
}
```

## Images

### List Images
command:    
```json     
curl -si -H"X-Auth-Token:1:admin" -X GET -H "Content-type: application/json" http://localhost:9999/v2/1/images
```
response:
```json
HTTP/1.1 200 OK
Server: grizzly/2.3.8
x-compute-request-id: req-8b0bb833-f4b5-4325-a566-1aad4bb694f0
Content-Type: application/json
Date: Mon, 15 Feb 2016 03:57:07 GMT
Content-Length: 371

{
  "images" : [ {
    "id" : "017bec68-05d4-42e8-834a-b3a64ba7341e",
    "name" : "cirros-snapshot-jcnet",
    "links" : [ {
      "rel" : "self",
      "href" : "http://localhost:9999/v2/1/images/017bec68-05d4-42e8-834a-b3a64ba7341e"
    }, {
      "rel" : "bookmark",
      "href" : "http://localhost:9999/1/images/017bec68-05d4-42e8-834a-b3a64ba7341e"
    } ]
  } ]
}
```

### List Images Detail
command:    
```json     
curl -si -H"X-Auth-Token:1:admin" -X GET -H "Content-type: application/json" http://localhost:9999/v2/1/images/detail
```
response:
```json
HTTP/1.1 200 OK
Server: grizzly/2.3.8
x-compute-request-id: req-f2dbf95e-7e62-4d27-8f75-f7eddc3881b4
Content-Type: application/json
Date: Thu, 18 Feb 2016 10:28:10 GMT
Content-Length: 1400

{
  "images" : [ {
    "id" : "017bec68-05d4-42e8-834a-b3a64ba7341e",
    "status" : "ACTIVE",
    "name" : "cirros-snapshot-jcnet",
    "progress" : null,
    "minRam" : 0,
    "minDisk" : 0,
    "created" : "2015-07-13T09:41:53Z",
    "updated" : null,
    "metadata" : {
      "instance_type_vcpus" : "1",
      "instance_type_flavorid" : "922faa0a-ae78-499c-a494-bfc6e2c26a00",
      "network_allocated" : "True",
      "instance_type_root_gb" : "0",
      "instance_type_memory_mb" : "512",
      "minDisk" : "0",
      "instance_type_swap" : "1",
      "instance_type_id" : "6",
      "base_image_ref" : "b1222a92-3bb1-4065-a9ca-cd11caef568f",
      "instance_type_ephemeral_gb" : "0",
      "ramdisk_id" : "null",
      "image_location" : "snapshot",
      "image_state" : "available",
      "image_type" : "snapshot",
      "kernel_id" : "null",
      "owner_id" : "7fb44a8ffc6e419497d94b8b2c13fee5",
      "user_id" : "7e84a35aed5c41a491c0aee8b7c7a9be",
      "instance_type_name" : "m1.tiny",
      "instance_uuid" : "30d563ce-f7a7-476a-b7e9-9baa1b2a4453",
      "instance_type_rxtx_factor" : "1.0"
    },
    "server" : null,
    "links" : [ {
      "rel" : "self",
      "href" : "http://localhost:9999/v2/1/images/017bec68-05d4-42e8-834a-b3a64ba7341e"
    }, {
      "rel" : "bookmark",
      "href" : "http://localhost:9999/1/images/017bec68-05d4-42e8-834a-b3a64ba7341e"
    } ]
  } ]
}
```

### Get Image
command:    
```json    
curl -si -H"X-Auth-Token:1:admin" -X GET -H "Content-type: application/json" http://localhost:9999/v2/1/images/017bec68-05d4-42e8-834a-b3a64ba7341e
```
response:
```json
HTTP/1.1 200 OK
Server: grizzly/2.3.8
x-compute-request-id: req-5bf5262e-ba2f-4198-8894-e1d2d0b21d10
Content-Type: application/json
Date: Mon, 15 Feb 2016 03:59:02 GMT
Content-Length: 1338

{
  "image" : {
    "id" : "017bec68-05d4-42e8-834a-b3a64ba7341e",
    "status" : "ACTIVE",
    "name" : "cirros-snapshot-jcnet",
    "progress" : null,
    "minRam" : 0,
    "minDisk" : 0,
    "created" : "2015-07-13T09:41:53Z",
    "updated" : null,
    "metadata" : {
      "instance_type_vcpus" : "1",
      "instance_type_flavorid" : "922faa0a-ae78-499c-a494-bfc6e2c26a00",
      "network_allocated" : "True",
      "instance_type_root_gb" : "0",
      "instance_type_memory_mb" : "512",
      "minDisk" : "0",
      "instance_type_swap" : "1",
      "instance_type_id" : "6",
      "base_image_ref" : "b1222a92-3bb1-4065-a9ca-cd11caef568f",
      "instance_type_ephemeral_gb" : "0",
      "image_location" : "snapshot",
      "image_type" : "snapshot",
      "image_state" : "available",
      "owner_id" : "7fb44a8ffc6e419497d94b8b2c13fee5",
      "user_id" : "7e84a35aed5c41a491c0aee8b7c7a9be",
      "instance_type_name" : "m1.tiny",
      "instance_uuid" : "30d563ce-f7a7-476a-b7e9-9baa1b2a4453",
      "instance_type_rxtx_factor" : "1.0"
    },
    "server" : null,
    "links" : [ {
      "rel" : "self",
      "href" : "http://localhost:9999/v2/1/images/017bec68-05d4-42e8-834a-b3a64ba7341e"
    }, {
      "rel" : "bookmark",
      "href" : "http://localhost:9999/1/images/017bec68-05d4-42e8-834a-b3a64ba7341e"
    } ]
  }
}
```

### Remove Image
command:    
```json    
curl -si -H"X-Auth-Token:1:admin" -X DELETE -H "Content-type: application/json" http://localhost:9999/v2/1/images/940d789c-f65b-48b3-959c-c02aa6135b8c
```
response:
```json
HTTP/1.1 204 No Content
Server: grizzly/2.3.8
x-compute-request-id: req-03e46422-548a-4845-b019-b07a0225db50
Date: Mon, 15 Feb 2016 09:34:32 GMT
```

## Image Metadata

### List Image Metadata
command:    
```json    
curl -si -H"X-Auth-Token:1:admin" -X GET -H "Content-type: application/json" http://localhost:9999/v2/1/images/017bec68-05d4-42e8-834a-b3a64ba7341e/metadata
```
response:
```json
HTTP/1.1 200 OK
Server: grizzly/2.3.8
x-compute-request-id: req-8375293c-eb75-4192-b819-4d0bf539fef2
Content-Type: application/json
Date: Thu, 18 Feb 2016 10:35:17 GMT
Content-Length: 766

{
  "metadata" : {
    "instance_type_vcpus" : "1",
    "instance_type_flavorid" : "922faa0a-ae78-499c-a494-bfc6e2c26a00",
    "network_allocated" : "True",
    "instance_type_root_gb" : "0",
    "instance_type_memory_mb" : "512",
    "minDisk" : "0",
    "instance_type_swap" : "1",
    "instance_type_id" : "6",
    "base_image_ref" : "b1222a92-3bb1-4065-a9ca-cd11caef568f",
    "instance_type_ephemeral_gb" : "0",
    "image_location" : "snapshot",
    "image_state" : "available",
    "image_type" : "snapshot",
    "owner_id" : "7fb44a8ffc6e419497d94b8b2c13fee5",
    "user_id" : "7e84a35aed5c41a491c0aee8b7c7a9be",
    "instance_type_name" : "m1.tiny",
    "instance_type_rxtx_factor" : "1.0",
    "instance_uuid" : "30d563ce-f7a7-476a-b7e9-9baa1b2a4453"
  }
}
```

### Get Image Metadata
command:    
```json    
curl -si -H"X-Auth-Token:1:admin" -X GET -H "Content-type: application/json" http://localhost:9999/v2/1/images/017bec68-05d4-42e8-834a-b3a64ba7341e/metadata/owner_id
```
response:
```json
HTTP/1.1 200 OK
Server: grizzly/2.3.8
x-compute-request-id: req-d2b87c20-c6f2-4bba-805d-99421416528e
Content-Type: application/json
Date: Thu, 18 Feb 2016 10:45:29 GMT
Content-Length: 72

{
  "meta" : {
    "owner_id" : "7fb44a8ffc6e419497d94b8b2c13fee5"
  }
}
```

### Create Image Metadata Items
command:    
```json    
curl -si -H"X-Auth-Token:1:admin" -X PUT -H "Content-type: application/json" http://localhost:9999/v2/1/images/017bec68-05d4-42e8-834a-b3a64ba7341e/metadata/ -d '{"metadata":{"foo":"FOO VALUE"}}'
```
response:
```json
HTTP/1.1 200 OK
Server: grizzly/2.3.8
x-compute-request-id: req-86c5fc3e-5727-48bf-b233-8feb0c4e55a0
Content-Type: application/json
Date: Thu, 18 Feb 2016 10:46:59 GMT
Content-Length: 48

{
  "metadata" : {
    "foo" : "FOO VALUE"
  }
}
```

### Update Image Metadata Items
command:    
```json    
curl -si -H"X-Auth-Token:1:admin" -X POST -H "Content-type: application/json" http://localhost:9999/v2/1/servers/94ca9931-8517-4eb7-9ce2-5ad777ec9d64/metadata/ -d '{"metadata":{"foo":"FOO VALUE2"}}'
```
response:
```json
HTTP/1.1 200 OK
Server: grizzly/2.3.8
x-compute-request-id: req-7cab450e-8180-4329-88d9-a3e4a92e6770
Content-Type: application/json
Date: Thu, 18 Feb 2016 10:08:09 GMT
Content-Length: 122

{
  "metadata" : {
    "host" : "9df08b69043efd9f65a52b7302a4a640e4187700bc9aeb056df76f5d",
    "foo" : "FOO VALUE2"
  }
}
```

### Create Image Metadata Item
command:    
```json    
curl -si -H"X-Auth-Token:1:admin" -X PUT -H "Content-type: application/json" http://localhost:9999/v2/1/images/017bec68-05d4-42e8-834a-b3a64ba7341e/metadata/foo2 -d '{"meta":{"foo2":"FOO VALUE"}}'
```
response:
```json
HTTP/1.1 200 OK
Server: grizzly/2.3.8
x-compute-request-id: req-37c61ee0-6ff1-45f2-80c2-fa05bfad17c3
Content-Type: application/json
Date: Thu, 18 Feb 2016 11:00:44 GMT
Content-Length: 45

{
  "meta" : {
    "foo2" : "FOO VALUE"
  }
}
```

### Remove Image Metadata Item
command:    
```json    
curl -si -H"X-Auth-Token:1:admin" -X DELETE -H "Content-type: application/json" http://localhost:9999/v2/1/images/017bec68-05d4-42e8-834a-b3a64ba7341e/metadata/foo
```
response:
```json
HTTP/1.1 204 No Content
Server: grizzly/2.3.8
x-compute-request-id: req-87d1b226-f293-40b8-a18c-d2f99045d3cc
Date: Thu, 18 Feb 2016 11:04:25 GMT
```

## Limits

### List Limits
command:    
```json   
curl -si -H"X-Auth-Token:1:admin" -X GET -H "Content-type: application/json" http://localhost:9999/v2/1/limits
```
response:
```json
HTTP/1.1 200 OK
Server: grizzly/2.3.8
x-compute-request-id: req-aa68fb60-3e81-421d-834b-4a634eb29f76
Content-Type: application/json
Date: Fri, 19 Feb 2016 02:30:02 GMT
Content-Length: 404

{
  "limits" : {
    "rate" : [ ],
    "absolute" : {
      "maxServerMeta" : -1,
      "maxPersonality" : -1,
      "maxImageMeta" : -1,
      "maxPersonalitySize" : -1,
      "maxTotalCores" : -1,
      "maxTotalInstances" : -1,
      "maxTotalRAMSize" : -1,
      "maxSecurityGroupRules" : -1,
      "maxTotalKeypairs" : -1,
      "maxSecurityGroups" : -1,
      "maxTotalFloatingIps" : -1
    }
  }
}
```

## Availability Zone

### List Availability Zone
command:    
```json     
curl -si -H"X-Auth-Token:1:admin" -X GET -H "Content-type: application/json" http://localhost:9999/v2/1/os-availability-zone
```
response:
```json
HTTP/1.1 200 OK
Server: grizzly/2.3.8
x-compute-request-id: req-8d6c2a15-b54d-40de-8487-8d8ee974c97e
Content-Type: application/json
Date: Fri, 19 Feb 2016 06:22:37 GMT
Content-Length: 136

{
  "availabilityZoneInfo" : [ {
    "zoneState" : {
      "available" : true
    },
    "zoneName" : "nova",
    "hosts" : null
  } ]
}
```

### List Availability Zone Detail
command:    
```json     
curl -si -H"X-Auth-Token:1:admin" -X GET -H "Content-type: application/json" http://localhost:9999/v2/1/os-availability-zone/detail
```
response:
```json
HTTP/1.1 200 OK
Server: grizzly/2.3.8
x-compute-request-id: req-1195111a-6fdf-4c5f-bf72-a4bb4e258560
Content-Type: application/json
Date: Fri, 19 Feb 2016 06:31:00 GMT
Content-Length: 135

{
  "availabilityZoneInfo" : [ {
    "zoneState" : {
      "available" : true
    },
    "zoneName" : "nova",
    "hosts" : { }
  } ]
}
```

## Volumes

### Add Volume
command:    
```json   
curl -si -H"X-Auth-Token:1:admin" -X POST -H "Content-type: application/json" -d '{"volume":{"display_name":"vol-001","display_description":"Another Volume.","size":"1","volume_type": "4aafe9fb-3e33-4ffd-adb0-3d95c76370ce","metadata": {"contents": "junk"},"availability_zone": "nova"}}' http://localhost:9999/v2/1/os-volumes
```
response:
```json
HTTP/1.1 200 OK
Server: grizzly/2.3.8
x-compute-request-id: req-91c5b4f4-0f71-4e3c-9c64-4529f45b14fa
Content-Type: application/json
Date: Tue, 23 Feb 2016 10:59:59 GMT
Content-Length: 395

{
  "volume" : {
    "id" : "6c10c83b-bb5f-42d2-967b-ca3870cbef9c",
    "status" : "PENDING",
    "availabilityZone" : "nova",
    "volumeType" : "disk",
    "snapshotId" : null,
    "attachments" : [ ],
    "metadata" : {
      "contents" : "junk"
    },
    "createdAt" : "2016-02-23T10:53:04Z",
    "size" : 1,
    "displayName" : "vol-001",
    "displayDescription" : "Another Volume."
  }
}
```

### List Volumes
command:    
```json
 curl -si -H"X-Auth-Token:1:admin" -X GET -H "Content-type: application/json" http://localhost:9999/v2/1/os-volumes
```
response:
```json
HTTP/1.1 200 OK
Server: grizzly/2.3.8
x-compute-request-id: req-70c30e2f-1efb-4ae4-b207-b836735e1ede
Content-Type: application/json
Date: Tue, 23 Feb 2016 11:01:57 GMT
Content-Length: 1702

{
  "volumes" : [ {
    "id" : "6c10c83b-bb5f-42d2-967b-ca3870cbef9c",
    "status" : "AVAILABLE",
    "availabilityZone" : "nova",
    "volumeType" : "disk",
    "snapshotId" : null,
    "attachments" : [ ],
    "metadata" : {
      "contents" : "junk"
    },
    "createdAt" : "2016-02-23T10:53:04Z",
    "size" : 1,
    "displayName" : "vol-001",
    "displayDescription" : "Another Volume."
  }, {
    "id" : "bf9a6546-c99f-4161-b975-e91c94f37302",
    "status" : "AVAILABLE",
    "availabilityZone" : "nova",
    "volumeType" : null,
    "snapshotId" : null,
    "attachments" : [ ],
    "metadata" : { },
    "createdAt" : "2015-09-25T06:08:00Z",
    "size" : 1,
    "displayName" : null,
    "displayDescription" : null
  }, {
    "id" : "2eff7b83-414a-4f88-b97f-6be2d4e72dd5",
    "status" : "AVAILABLE",
    "availabilityZone" : "nova",
    "volumeType" : "disk",
    "snapshotId" : null,
    "attachments" : [ ],
    "metadata" : {
      "readonly" : "False"
    },
    "createdAt" : "2015-07-16T06:17:18Z",
    "size" : 1,
    "displayName" : null,
    "displayDescription" : null
  }, {
    "id" : "f33a5c03-910d-47a6-af99-e8534853792c",
    "status" : "AVAILABLE",
    "availabilityZone" : "nova",
    "volumeType" : "disk",
    "snapshotId" : null,
    "attachments" : [ {
      "id" : "f33a5c03-910d-47a6-af99-e8534853792c",
      "volumeId" : "f33a5c03-910d-47a6-af99-e8534853792c",
      "serverId" : "94ca9931-8517-4eb7-9ce2-5ad777ec9d64",
      "device" : "/dev/vdd"
    } ],
    "metadata" : {
      "attached_mode" : "rw",
      "readonly" : "False"
    },
    "createdAt" : "2015-07-16T06:13:40Z",
    "size" : 1,
    "displayName" : "vol",
    "displayDescription" : null
  } ]
}
```

### List Volumes Detail
command:    
```json
curl -si -H"X-Auth-Token:1:admin" -X GET -H "Content-type: application/json" http://localhost:9999/v2/1/os-volumes/detail
```
response:
```json
HTTP/1.1 200 OK
Server: grizzly/2.3.8
x-compute-request-id: req-2c9a70fd-810a-4034-bd81-e47048c38b9d
Content-Type: application/json
Date: Tue, 23 Feb 2016 11:03:40 GMT
Content-Length: 1702

{
  "volumes" : [ {
    "id" : "6c10c83b-bb5f-42d2-967b-ca3870cbef9c",
    "status" : "AVAILABLE",
    "availabilityZone" : "nova",
    "volumeType" : "disk",
    "snapshotId" : null,
    "attachments" : [ ],
    "metadata" : {
      "contents" : "junk"
    },
    "createdAt" : "2016-02-23T10:53:04Z",
    "size" : 1,
    "displayName" : "vol-001",
    "displayDescription" : "Another Volume."
  }, {
    "id" : "bf9a6546-c99f-4161-b975-e91c94f37302",
    "status" : "AVAILABLE",
    "availabilityZone" : "nova",
    "volumeType" : null,
    "snapshotId" : null,
    "attachments" : [ ],
    "metadata" : { },
    "createdAt" : "2015-09-25T06:08:00Z",
    "size" : 1,
    "displayName" : null,
    "displayDescription" : null
  }, {
    "id" : "2eff7b83-414a-4f88-b97f-6be2d4e72dd5",
    "status" : "AVAILABLE",
    "availabilityZone" : "nova",
    "volumeType" : "disk",
    "snapshotId" : null,
    "attachments" : [ ],
    "metadata" : {
      "readonly" : "False"
    },
    "createdAt" : "2015-07-16T06:17:18Z",
    "size" : 1,
    "displayName" : null,
    "displayDescription" : null
  }, {
    "id" : "f33a5c03-910d-47a6-af99-e8534853792c",
    "status" : "AVAILABLE",
    "availabilityZone" : "nova",
    "volumeType" : "disk",
    "snapshotId" : null,
    "attachments" : [ {
      "id" : "f33a5c03-910d-47a6-af99-e8534853792c",
      "volumeId" : "f33a5c03-910d-47a6-af99-e8534853792c",
      "serverId" : "94ca9931-8517-4eb7-9ce2-5ad777ec9d64",
      "device" : "/dev/vdd"
    } ],
    "metadata" : {
      "attached_mode" : "rw",
      "readonly" : "False"
    },
    "createdAt" : "2015-07-16T06:13:40Z",
    "size" : 1,
    "displayName" : "vol",
    "displayDescription" : null
  } ]
}
```

### Get Volume
command:    
```json
curl -si -H"X-Auth-Token:1:admin" -X GET -H "Content-type: application/json" http://localhost:9999/v2/1/os-volumes/6c10c83b-bb5f-42d2-967b-ca3870cbef9c
```
response:
```json
HTTP/1.1 200 OK
Server: grizzly/2.3.8
x-compute-request-id: req-614fdf75-b694-4273-8017-9248d1199552
Content-Type: application/json
Date: Tue, 23 Feb 2016 11:05:54 GMT
Content-Length: 397

{
  "volume" : {
    "id" : "6c10c83b-bb5f-42d2-967b-ca3870cbef9c",
    "status" : "AVAILABLE",
    "availabilityZone" : "nova",
    "volumeType" : "disk",
    "snapshotId" : null,
    "attachments" : [ ],
    "metadata" : {
      "contents" : "junk"
    },
    "createdAt" : "2016-02-23T10:53:04Z",
    "size" : 1,
    "displayName" : "vol-001",
    "displayDescription" : "Another Volume."
  }
}
```

### Remove Volume
command:    
```json    
curl -si -H"X-Auth-Token:1:admin" -X DELETE -H "Content-type: application/json" http://localhost:9999/v2/1/os-volumes/6c10c83b-bb5f-42d2-967b-ca3870cbef9c
```
response:
```json
HTTP/1.1 202 Accepted
Server: grizzly/2.3.8
x-compute-request-id: req-e715bbb3-2bfa-460c-8ab5-84f0db3028c8
Date: Tue, 23 Feb 2016 11:09:00 GMT
Content-Length: 0
```

## Snapshots

### Add Snapshot
command:    
```json   
curl -si -H"X-Auth-Token:1:admin" -X POST -H "Content-type: application/json" -d '{"snapshot": {"display_name": "snap-001","display_description": "Daily backup","volume_id":"bf9a6546-c99f-4161-b975-e91c94f37302"}}'  http://localhost:9999/v2/1/os-snapshots/
```
response:
```json
HTTP/1.1 200 OK
Server: grizzly/2.3.8
x-compute-request-id: req-6cbcbab3-526d-4b71-8016-b12df63d63a2
Content-Type: application/json
Date: Wed, 24 Feb 2016 02:39:22 GMT
Content-Length: 290

{
  "snapshot" : {
    "id" : "3b7bae32-2f27-45d2-b08d-26494a64e221",
    "status" : "PENDING",
    "volumeId" : "bf9a6546-c99f-4161-b975-e91c94f37302",
    "size" : 1,
    "createdAt" : "2016-02-24T02:32:26Z",
    "displayName" : "snap-001",
    "displayDescription" : "Daily backup"
  }
}
```

### List Snapshots
command:    
```json
 curl -si -H"X-Auth-Token:1:admin" -X GET -H "Content-type: application/json" http://localhost:9999/v2/1/os-snapshots
```
response:
```json
HTTP/1.1 200 OK
Server: grizzly/2.3.8
x-compute-request-id: req-04e7a989-6b86-40f1-8ab1-071df9df30be
Content-Type: application/json
Date: Wed, 24 Feb 2016 02:27:13 GMT
Content-Length: 287

{
  "snapshots" : [ {
    "id" : "5dc8e609-1a76-4328-9316-7bc698fc689b",
    "status" : "AVAILABLE",
    "volumeId" : "bf9a6546-c99f-4161-b975-e91c94f37302",
    "size" : 1,
    "createdAt" : "2016-02-24T02:14:25Z",
    "displayName" : "snapshot-1",
    "displayDescription" : ""
  } ]
}
```

### List Snapshots Detail
command:    
```json
curl -si -H"X-Auth-Token:1:admin" -X GET -H "Content-type: application/json" http://localhost:9999/v2/1/os-snapshots/detail
```
response:
```json
HTTP/1.1 200 OK
Server: grizzly/2.3.8
x-compute-request-id: req-224c611b-0dea-43d6-a6fe-9dee07c0cade
Content-Type: application/json
Date: Wed, 24 Feb 2016 02:31:28 GMT
Content-Length: 287

{
  "snapshots" : [ {
    "id" : "5dc8e609-1a76-4328-9316-7bc698fc689b",
    "status" : "AVAILABLE",
    "volumeId" : "bf9a6546-c99f-4161-b975-e91c94f37302",
    "size" : 1,
    "createdAt" : "2016-02-24T02:14:25Z",
    "displayName" : "snapshot-1",
    "displayDescription" : ""
  } ]
}
```

### Get Snapshot
command:    
```json
curl -si -H"X-Auth-Token:1:admin" -X GET -H "Content-type: application/json" http://localhost:9999/v2/1/os-snapshots/5dc8e609-1a76-4328-9316-7bc698fc689b
```
response:
```json
HTTP/1.1 200 OK
Server: grizzly/2.3.8
x-compute-request-id: req-aff21033-5889-4b23-9c78-ea176b8ba3ab
Content-Type: application/json
Date: Wed, 24 Feb 2016 02:32:07 GMT
Content-Length: 282

{
  "snapshot" : {
    "id" : "5dc8e609-1a76-4328-9316-7bc698fc689b",
    "status" : "AVAILABLE",
    "volumeId" : "bf9a6546-c99f-4161-b975-e91c94f37302",
    "size" : 1,
    "createdAt" : "2016-02-24T02:14:25Z",
    "displayName" : "snapshot-1",
    "displayDescription" : ""
  }
}
```

### Remove Snapshot
command:    
```json    
curl -si -H"X-Auth-Token:1:admin" -X DELETE -H "Content-type: application/json" http://localhost:9999/v2/1/os-snapshots/3b7bae32-2f27-45d2-b08d-26494a64e221
```
response:
```json
HTTP/1.1 202 Accepted
Server: grizzly/2.3.8
x-compute-request-id: req-250cc6c7-beb3-4aa5-952c-aa9a90804f97
Date: Wed, 24 Feb 2016 02:55:16 GMT
Content-Length: 0
```
