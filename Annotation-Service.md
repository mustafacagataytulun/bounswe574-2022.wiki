Annotation service is the store for annotations which abides the [Web Annotation Protocol](https://www.w3.org/TR/annotation-protocol/). It is run on Cloud Run service of Google Cloud Platform as a container and uses MongoDB database via Cloud Atlas service of MongoDB. The service is served on https://annotations.mustafatulun.com/ URL.

Note that, the term _annotation client_ is used in this document as the program or application which sends requests to the annotation service and receive responses from the annotation service to create or retrieve annotations.

## Creating New Annotations
Annotations can be created in annotation containers. The choice of the name of annotation containers is up to the annotation client.

Here is an example code to create an annotation by using Python `requests` library.

```python
import requests

url = "https://annotations.mustafatulun.com/annotations/"

payload = "{\n    \"@context\": \"http://www.w3.org/ns/anno.jsonld\",\n    \"type\": \"Annotation\",\n    \"body\": {\n        \"type\": \"TextualBody\",\n        \"value\": \"I like this page!\"\n    },\n    \"target\": {\n        \"source\": \"http://example.org/page12\",\n        \"selector\": {\n            \"type\": \"TextQuoteSelector\",\n            \"exact\": \"anotation\",\n            \"prefix\": \"this is an \",\n            \"suffix\": \" that has some\"\n        }\n    }\n}"
headers = {
  'Content-Type': 'application/ld+json; profile="http://www.w3.org/ns/anno.jsonld"'
}

response = requests.request("POST", url, headers=headers, data=payload)

print(response.text)
```

There are two important points here besides the payload body:

1. In the example code, the URL contains the part `annotations`. This is the container name or ID which can be used to store different annotations in different containers. For example, it can be used for differentiating annotations from different websites or from different pages on the same website. This value is up to the annotation client. Annotation containers are automatically created on the first annotation creation request, so annotation client does not need to do any special operation to create annotation containers.

2. `Content-Type` of the request must be `application/ld+json; profile="http://www.w3.org/ns/anno.jsonld"` as in the example code. This is a requirement of the Web Annotation Protocol.

Here is an example result:

```json
{
    "@context": "http://www.w3.org/ns/anno.jsonld",
    "type": "Annotation",
    "body": {
        "type": "TextualBody",
        "value": "I like this page!"
    },
    "target": {
        "source": "http://example.org/page12",
        "selector": {
            "type": "TextQuoteSelector",
            "exact": "anotation",
            "prefix": "this is an ",
            "suffix": " that has some"
        }
    },
    "created": "2022-12-06T10:07:46.437524",
    "id": "https://annotation.mustafatulun.com/annotations/638f1472572aa392452b958c"
}
```

## Getting Annotations
Retrieval of annotations comes in two parts: One is retrieving the details of the annotation container and the other is retrieving annotation collection in pages.

### Getting Details of Annotation Container
Here is an example code to get the details of the annotation container by using Python `requests` library.

```python
import requests

url = "https://annotations.mustafatulun.com/annotations/"

payload={}
headers = {
  'Content-Type': 'application/ld+json; profile="http://www.w3.org/ns/anno.jsonld"'
}

response = requests.request("GET", url, headers=headers, data=payload)

print(response.text)
```

This GET request does not have any body, but an annotation client should be aware of these:

1. URL must match the URL when creating the annotation, i.e. annotation client must use the correct container name or ID.

2. `Content-Type` of the request must be `application/ld+json; profile="http://www.w3.org/ns/anno.jsonld"` as in the example code. This is a requirement of the Web Annotation Protocol.

An example response is like this:

```json
{
    "@context": [
        "http://www.w3.org/ns/anno.jsonld",
        "http://www.w3.org/ns/ldp.jsonld"
    ],
    "id": "https://annotation.mustafatulun.com/annotations/",
    "type": [
        "BasicContainer",
        "AnnotationCollection"
    ],
    "total": 5,
    "first": {
        "id": "https://annotation.mustafatulun.com/annotations/?page=0",
        "type": "AnnotationPage",
        "items": [
            {
                "type": "Annotation",
                "body": {
                    "type": "TextualBody",
                    "value": "I like this page!"
                },
                "target": {
                    "source": "http://example.org/page4324",
                    "selector": {
                        "type": "TextQuoteSelector",
                        "exact": "anotation",
                        "prefix": "this is an ",
                        "suffix": " that has some"
                    }
                },
                "created": "2022-12-05T20:05:42.595156",
                "id": "https://annotation.mustafatulun.com/annotations/638e4f16c2c9a42d1daa8b68"
            },
            {
                "type": "Annotation",
                "body": {
                    "type": "TextualBody",
                    "value": "I like this page!"
                },
                "target": {
                    "source": "http://example.org/page123",
                    "selector": {
                        "type": "TextQuoteSelector",
                        "exact": "anotation",
                        "prefix": "this is an ",
                        "suffix": " that has some"
                    }
                },
                "created": "2022-12-05T20:05:56.084574",
                "id": "https://annotation.mustafatulun.com/annotations/638e4f245ca5187e32bce520"
            },
            {
                "type": "Annotation",
                "body": {
                    "type": "TextualBody",
                    "value": "I like this page!"
                },
                "target": {
                    "source": "http://example.org/page43",
                    "selector": {
                        "type": "TextQuoteSelector",
                        "exact": "anotation",
                        "prefix": "this is an ",
                        "suffix": " that has some"
                    }
                },
                "created": "2022-12-05T20:05:59.826034",
                "id": "https://annotation.mustafatulun.com/annotations/638e4f275ca5187e32bce522"
            },
            {
                "type": "Annotation",
                "body": {
                    "type": "TextualBody",
                    "value": "I like this page!"
                },
                "target": {
                    "source": "http://example.org/page75",
                    "selector": {
                        "type": "TextQuoteSelector",
                        "exact": "anotation",
                        "prefix": "this is an ",
                        "suffix": " that has some"
                    }
                },
                "created": "2022-12-05T20:06:03.965419",
                "id": "https://annotation.mustafatulun.com/annotations/638e4f2b5ca5187e32bce524"
            },
            {
                "type": "Annotation",
                "body": {
                    "type": "TextualBody",
                    "value": "I like this page!"
                },
                "target": {
                    "source": "http://example.org/page12",
                    "selector": {
                        "type": "TextQuoteSelector",
                        "exact": "anotation",
                        "prefix": "this is an ",
                        "suffix": " that has some"
                    }
                },
                "created": "2022-12-06T10:07:46.437524",
                "id": "https://annotation.mustafatulun.com/annotations/638f1472572aa392452b958c"
            }
        ]
    },
    "last": "https://annotation.mustafatulun.com/annotations/?page=0"
}
```

### Getting Annotation Collection
Here is an example code to get the annotation collection by using Python `requests` library.

```python
import requests

url = "https://annotations.mustafatulun.com/annotations/?page=0"

payload={}
headers = {
  'Content-Type': 'application/ld+json; profile="http://www.w3.org/ns/anno.jsonld"'
}

response = requests.request("GET", url, headers=headers, data=payload)

print(response.text)
```

This code is nearly identical to retrieval of annotation container details. The only difference is the `?page=0` query string. This means that the annotation client is trying to retrieve the first page of the annotation collection in that annotation container. The result contains `prev` and `next` fields which allows the annotation client to traverse through the whole annotation collection. These annotation pages are implemented as per the [Activity Streams 2.0](https://www.w3.org/TR/activitystreams-core/) specification.

An example response is like this:

```json
{
    "@context": "http://www.w3.org/ns/anno.jsonld",
    "id": "https://annotation.mustafatulun.com/annotations/?page=0",
    "type": "AnnotationPage",
    "partOf": {
        "id": "https://annotation.mustafatulun.com/annotations/",
        "total": 5
    },
    "startIndex": 0,
    "items": [
        {
            "type": "Annotation",
            "body": {
                "type": "TextualBody",
                "value": "I like this page!"
            },
            "target": {
                "source": "http://example.org/page4324",
                "selector": {
                    "type": "TextQuoteSelector",
                    "exact": "anotation",
                    "prefix": "this is an ",
                    "suffix": " that has some"
                }
            },
            "created": "2022-12-05T20:05:42.595156",
            "id": "https://annotation.mustafatulun.com/annotations/638e4f16c2c9a42d1daa8b68"
        },
        {
            "type": "Annotation",
            "body": {
                "type": "TextualBody",
                "value": "I like this page!"
            },
            "target": {
                "source": "http://example.org/page123",
                "selector": {
                    "type": "TextQuoteSelector",
                    "exact": "anotation",
                    "prefix": "this is an ",
                    "suffix": " that has some"
                }
            },
            "created": "2022-12-05T20:05:56.084574",
            "id": "https://annotation.mustafatulun.com/annotations/638e4f245ca5187e32bce520"
        },
        {
            "type": "Annotation",
            "body": {
                "type": "TextualBody",
                "value": "I like this page!"
            },
            "target": {
                "source": "http://example.org/page43",
                "selector": {
                    "type": "TextQuoteSelector",
                    "exact": "anotation",
                    "prefix": "this is an ",
                    "suffix": " that has some"
                }
            },
            "created": "2022-12-05T20:05:59.826034",
            "id": "https://annotation.mustafatulun.com/annotations/638e4f275ca5187e32bce522"
        },
        {
            "type": "Annotation",
            "body": {
                "type": "TextualBody",
                "value": "I like this page!"
            },
            "target": {
                "source": "http://example.org/page75",
                "selector": {
                    "type": "TextQuoteSelector",
                    "exact": "anotation",
                    "prefix": "this is an ",
                    "suffix": " that has some"
                }
            },
            "created": "2022-12-05T20:06:03.965419",
            "id": "https://annotation.mustafatulun.com/annotations/638e4f2b5ca5187e32bce524"
        },
        {
            "type": "Annotation",
            "body": {
                "type": "TextualBody",
                "value": "I like this page!"
            },
            "target": {
                "source": "http://example.org/page12",
                "selector": {
                    "type": "TextQuoteSelector",
                    "exact": "anotation",
                    "prefix": "this is an ",
                    "suffix": " that has some"
                }
            },
            "created": "2022-12-06T10:07:46.437524",
            "id": "https://annotation.mustafatulun.com/annotations/638f1472572aa392452b958c"
        }
    ]
}
```

The service supports filtering annotations by `target` and `creator`. They can be given via query string parameters. Here is an example of this:

```python
import requests

url = "https://annotations.mustafatulun.com/annotations/?page=0&target=http%3A%2F%2Fexample.org%2Fpage52&creator=https%3A%2F%2Fexample.org%2Fusers%2F4"

payload={}
headers = {
  'Content-Type': 'application/ld+json; profile="http://www.w3.org/ns/anno.jsonld"'
}

response = requests.request("GET", url, headers=headers, data=payload)

print(response.text)
```

`target` and `creator` parameters are both optional. Therefore, the client could call the service with only target, only creator, both target and creator, or none of them.

## Deleting Annotations

The service supports deletion of annotations. The client should send an HTTP `DELETE` request to the URL of the annotation itself (i.e. the ID of the annotation). Here is an example code to delete an annotation by using Python `requests` library.

```python
import requests

url = "https://annotations.mustafatulun.com/annotations/638dd19ec6f3af4aa8124360"

payload={}
headers = {}

response = requests.request("DELETE", url, headers=headers, data=payload)

print(response.text)
```

The service returns an HTTP `204 No Content` result for successful deletion operations. If the annotation does not exist on the annotation service, the result will be an HTTP `404 Not Found` result with an informational message in its body:

```json
{
    "message": "The annotation does not exist."
}
```