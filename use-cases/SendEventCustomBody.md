# Send an event from a producer to a consumer system with a custom body

# Video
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

# Manual

## Description
```
Send an event from a producer system to a consumer system with custom body.
```


## Pre requisitos
```
- Have administrative access.
- Have a production system.
- Have a consumer system.
```

## Steps

1. **Login**

![image](https://user-images.githubusercontent.com/66818290/215903906-252af1cb-c56d-483f-bfdd-4da08a2af6c7.png)

2. **Create Aplication Resource**

![Create Source steps 1](https://user-images.githubusercontent.com/66818290/215908089-cc69e976-b803-42c7-89cc-cafb625617c6.png)
![Create  Source steps 2](https://user-images.githubusercontent.com/66818290/215908481-0daa45c3-6a5b-4b80-a29c-5129571853f9.png)

3. **Create Rol**

![Create Rol 1](https://user-images.githubusercontent.com/66818290/215909325-b1c53774-0ebc-4b07-9d3a-6b03c23c6180.png)

Select the App resource creado anteriormente y dar check al check button *.

![Create Rol 2](https://user-images.githubusercontent.com/66818290/215912400-f70cab58-0cc9-498a-8121-9c2d57738fa2.png)

4. **Create client and save credentials**

![Create Client 1](https://user-images.githubusercontent.com/66818290/215912876-355d17ba-4629-444d-9bc0-1e73b9795a8d.png)
![Create Client 2](https://user-images.githubusercontent.com/66818290/216036615-c997697c-3652-4394-8168-1cfa34b41603.png)
![Create Client 3](https://user-images.githubusercontent.com/66818290/216037048-268eaa50-464a-42b7-a402-b2a8dee6da00.png)

5. **Create producer system**

![Create Producer System](https://user-images.githubusercontent.com/66818290/216062640-41c17c73-c424-4a1c-a907-47ba65d7d0fb.png)

6. **Create consumer system**

![Create Consumer System](https://user-images.githubusercontent.com/66818290/216063285-08862ac8-2c27-4f56-8b57-a460ceeacaa8.png)
7. **Create Event**

![Create Event](https://user-images.githubusercontent.com/66818290/216064067-7d333821-b29d-4f87-9f3e-678e41db1cf3.png)

8. **Create Action**

First parth <br>
![image](https://user-images.githubusercontent.com/66818290/217098877-00df4082-ffbc-4167-b1c0-df06573ef2f9.png)

Second parth.
```text
This is a example of custom body, should be write with json path.
```
![image](https://user-images.githubusercontent.com/66818290/217099083-04abd19b-377f-493a-b681-74b00ec12e87.png)

9. **Create Contract**

```text
- The input **Mail recipients on error** is optional. They are the mails that received an email when an error appears.
```

![Creare Contract Custom Body](https://user-images.githubusercontent.com/66818290/217101237-8a2a1b1d-19e1-4fc9-9ea9-62918ba78f6f.png)

10. **Use tool to run the event and its associated contracts**

```text
- Send a **event-identifier** and **access-key**.
- Send in the body the parameters expected and written in the action.
- Should be return a successful message.
- Should be execute endpoint saved in actions to consumer system.
```
Send a event-identifier and access-key. <br>
![image](https://user-images.githubusercontent.com/66818290/216069122-d9f19ac8-a7bf-47ac-8844-da6ae81d7467.png)

Send the parameters in the body. <br>
![image](https://user-images.githubusercontent.com/66818290/217103589-ea62abcc-5c06-4623-bdc4-0440c912c7e3.png)

In the consumer system, I should receive the parameters sent. <br>
![image](https://user-images.githubusercontent.com/66818290/217104348-61d60564-5018-44a3-bc6f-3dad10e6e4a0.png)




