# Send an event from a producer to a consumer system with a custom body

In this video it will be shown how to conduce this use case.

:video_camera: [video](https://drive.google.com/file/d/1BXvH51XnwScLc2HSqd6gdDYYcr4T2M4j/view?usp=sharing)

## Parts

These objects body, query params, headers, oauth2-response are merged in one to be easy to query them using jsonpath

```
{
  "body" : {....},
  "query" : {....},
  "headers" : {....},
  "oauthResponse" : {
    "body" : {....},
    "headers" : {....}
  }
}
```
## Forward original body

```json
{}
```


## Ejemplo custom body

input

```
{
    "firstName": "John",
    "lastName": "doe",
    "age": 26,
    "address": {
        "streetAddress": "naist street",
        "city": "Nara",
        "postalCode": "630-0192"
    },
    "phoneNumbers": [
        {
            "type": "iPhone",
            "number": "0123-4567-8888"
        },
        {
            "type": "home",
            "number": "0123-4567-8910"
        }
    ]
}
```

mapping

```
{
  "primerNombre" : "${.body.firstName}",
  "foo" :  "bar"
}
```




## Oauth2 Client Security

![image](https://user-images.githubusercontent.com/3322836/182416351-0eed55f1-95dd-417f-8b3e-85f4b4f0f9a8.png)

- clientid/clientsecret are sent as json
- **oauthResponse.body** **oauthResponse.headers** will contain the data ready to be used with jsonpath