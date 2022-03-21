# View client secret: Functional document

| app          | feature id  | feature type | feature name       |
| :----------- | ----------- | :----------- | :----------------- |
| eventhos-web | feature_010 | web          | view client secret |

An admin updates the roles of a user.

## Authentication

-####LINK/REPLACE####-

## Full functional video

:video_camera: [full video](https://drive.google.com/file/d/1va8kK7rMouQCf9f2QL23-IHsiAtAZO39/view)

### Authorization

Video timestamp: [0:08](https://drive.google.com/file/d/1va8kK7rMouQCf9f2QL23-IHsiAtAZO39/view?t=8s)

| Role  | Option | Type |
| :---- | :----- | :--- |
| admin | `*`    | web  |

### User UI Flow

Video timestamp: [0:33](https://drive.google.com/file/d/1va8kK7rMouQCf9f2QL23-IHsiAtAZO39/view?t=33s)

| Local                                |
| ------------------------------------ |
| `http://localhost:4200/auth/clients` |

### Flow chart

Video timestamp: [0:55](https://drive.google.com/file/d/1va8kK7rMouQCf9f2QL23-IHsiAtAZO39/view?t=55s)

<!--@startuml
start
:User wants to view a client secret access;
:User goes to the clients page in the eventhos platform;
:User clicks on the secret key button in one of the rows of the clients table;
:The endpoint to get the client secret gets called;
if(Return an error) then (yes)
:Shows an error;
stop
endif
:A pop up with the client secret appears;
:User closes the pop-up clicking in close;
stop
@enduml  -->

![flow-diagram](https://drive.google.com/uc?export=view&id=1YxaBq2w6W1uH6DCRfmmFhjdmumTtuyHU)

## Change history

Ticket/Issues or a some id related to the project

| Stakeholder       | Project Manager | Team         | Date       | Description            |
| :---------------- | :-------------- | :----------- | :--------- | :--------------------- |
| usil architecture | Richard Leon    | Luis Huertas | 17-03-2022 | Version 0.0.2 released |

## Redactors

| redactor     | last updated |
| :----------- | ------------ |
| Luis Huertas | 14 Mar 2020  |
