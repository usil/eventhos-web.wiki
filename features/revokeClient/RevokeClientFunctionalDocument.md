# Revoke client: Functional document

| app          | feature id  | feature type | feature name  |
| :----------- | ----------- | :----------- | :------------ |
| eventhos-web | feature_012 | web          | revoke client |

An admin can revoke a client access.

## Authentication

-####LINK/REPLACE####-

## Full functional video

:video_camera: [full video](https://drive.google.com/file/d/1RPs03R5dTI1QOEKJvNHJuJ9QhlOOZNPh/view)

### Authorization

Video timestamp: [0:08](https://drive.google.com/file/d/1RPs03R5dTI1QOEKJvNHJuJ9QhlOOZNPh/view?t=8s)

| Role  | Option | Type |
| :---- | :----- | :--- |
| admin | `*`    | web  |

### User UI Flow

Video timestamp: [0:35](https://drive.google.com/file/d/1RPs03R5dTI1QOEKJvNHJuJ9QhlOOZNPh/view?t=35s)

| Local                                |
| ------------------------------------ |
| `http://localhost:4200/auth/clients` |

### Flow chart

Video timestamp: [0:50](https://drive.google.com/file/d/1RPs03R5dTI1QOEKJvNHJuJ9QhlOOZNPh/view?t=50s)

<!-- @startuml
start
:User wants to revoke a client access;
:User goes to the clients page in the eventhos platform;
switch(In the clients table the users clicks on the button)
case(Revoke button)
 :The revoke endpoint gets called with the options to revoke;
case(Ratify button)
 :The revoke endpoint gets called with the options to ratify;
endswitch
:Clients table gets updated;
stop
@enduml -->

![flow-diagram](https://drive.google.com/uc?export=view&id=1XK0skU2PRK0FBwFaQMTA__7PVjoHzCrb)

## Change history

Ticket/Issues or a some id related to the project

| Stakeholder       | Project Manager | Team         | Date       | Description            |
| :---------------- | :-------------- | :----------- | :--------- | :--------------------- |
| usil architecture | Richard Leon    | Luis Huertas | 17-03-2022 | Version 0.0.2 released |

## Redactors

| redactor     | last updated |
| :----------- | ------------ |
| Luis Huertas | 14 Mar 2020  |
