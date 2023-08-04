# Send an event from a producer to a consumer system with oauth2 authentication

# VIDEO

In this video it will be shown how to conduce this use case.

:video_camera: [video](https://drive.google.com/file/d/1znHp4XpueN7cjiDiGBwSCeiYtPJnRIeW/view?usp=sharing)

# MANUAL

## Description
```
Send an event from a producer to a consumer system with oauth2 authentication.
```


## Pre requisitos
```
- Have administrative access.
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

```text
- En el input de security selecciónar oauth2_client
```
![image](https://user-images.githubusercontent.com/66818290/216729117-1d93025e-668e-453c-95c9-4683faf24cbc.png)

```text
- Complete the oauth inputs.
- In the first input **token generation url** you must put the url which generates the access token.
- In the second input **token client id** you must put the token generated when creating the client.
- In the third input **token client secret** you must put the token generated when creating the client.
```
![Create Action Oauth inputs](https://user-images.githubusercontent.com/66818290/216079310-1bc25fcf-2841-4282-9c2d-7f3792572d6c.png)

```text
- In the inputs to send the headers do the following ...
```
![image](https://user-images.githubusercontent.com/66818290/216079655-3a082ce6-7570-4adf-866f-8225b3a54ffe.png)

```
${.oauthResponse.body.access_token}
```

```text
- It should look something like the following image ...
```

![Create Action with Ouath2](https://user-images.githubusercontent.com/66818290/216080744-254f9312-30af-44ad-86ec-dbe1580e6bd0.png)

9. **Create Contract**

![Create Contract 0auth2](https://user-images.githubusercontent.com/66818290/216730952-452e767b-113e-4583-8bcc-5c9545fa9b61.png)

10. **Use tool to run the event and its associated contracts**

```text
- Send a **event-identifier** and **access-key**.
- Should be return a successful message.
- Should be execute endpoint saved in actions to consumer system.
```

![image](https://user-images.githubusercontent.com/66818290/216731161-8f95ebf8-c1ee-4ec1-aea7-1e7a5fe74bda.png)
