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

## Jsopath

```
${.body.userId}
```
