# Send an event from a producer to a consumer system

In this video it will be shown how to conduce this use case.

# VIDEO
:video_camera: [video](https://drive.google.com/file/d/1lze2IM0vK02MErlbm7W7lntMcFI8txxA/view?usp=sharing)

# MANUAL

## Description
```
Enviar un evento desde un sistema productor a un sistema consumidor
```


## Pre requisitos
```
- Tener un sistema productor.
- Tener un sistema consumidor.
```

## Steps

1. **Login**
![image](https://user-images.githubusercontent.com/66818290/215903906-252af1cb-c56d-483f-bfdd-4da08a2af6c7.png)

2. **Create Aplication Resource**
<br>

![Create Source steps 1](https://user-images.githubusercontent.com/66818290/215908089-cc69e976-b803-42c7-89cc-cafb625617c6.png)

<br>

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

![Create Action](https://user-images.githubusercontent.com/66818290/216066169-86e42b8e-b935-42f7-8cd8-0018b81d6956.png)

9. **Create Contract**

![Create Contract](https://user-images.githubusercontent.com/66818290/216067008-e983c716-edb6-4ef7-9246-153fcc0016e3.png)

10. **Use tool to run the event and its associated contracts**

```text
- Send a **event-identifier** and **access-key**.
- Should be return a successful message.
- Should be execute endpoint saved in actions to consumer system.
```

![image](https://user-images.githubusercontent.com/66818290/216069122-d9f19ac8-a7bf-47ac-8844-da6ae81d7467.png)




