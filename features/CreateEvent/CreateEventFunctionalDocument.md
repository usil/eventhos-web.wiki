# Create event: Functional document

| app          | feature id  | feature type | feature name      |
| :----------- | ----------- | :----------- | :---------------- |
| eventhos-web | feature_023 | web          | create event form |

An admin creates an event

## Authentication

-####LINK/REPLACE####-

## Full functional video

:video_camera: [full video](https://drive.google.com/file/d/1vcaYlGFkYzd2z_ll4ZKkkjtQBPXMWesD/view)

### Authorization

Video timestamp: [0:08](https://drive.google.com/file/d/1vcaYlGFkYzd2z_ll4ZKkkjtQBPXMWesD/view?t=8s)

| Role  | Option | Type |
| :---- | :----- | :--- |
| admin | `*`    | web  |

### User UI Flow

Video timestamp: [0:25](https://drive.google.com/file/d/1vcaYlGFkYzd2z_ll4ZKkkjtQBPXMWesD/view?t=25s)

| Local                                   |
| --------------------------------------- |
| `http://localhost:4200/dashboard/event` |

### Flow chart

Video timestamp: [0:45](https://drive.google.com/file/d/1vcaYlGFkYzd2z_ll4ZKkkjtQBPXMWesD/view?t=45s)

<!-- @startuml
start
:User want to create an event;
:User goes to the events page in the eventhos plataform;
repeat :User fills in the form;
:All inputs get validated;
backward: Show error message;
repeat while (Form is valid) is (no) not (yes)
:User clicks on the create event button;
:The end point to create an event is called;
if(return an error) then(yes)
:Shows error message;
else (no)
:Events list gets updated;
endif
stop
@enduml -->

![flow-diagram](https://drive.google.com/uc?export=view&id=1MnPTLb9kLNYMFDqKiCCBg4RDtOrA8bdb)

## Change history

Ticket/Issues or a some id related to the project

| Stakeholder       | Project Manager | Team         | Date       | Description            |
| :---------------- | :-------------- | :----------- | :--------- | :--------------------- |
| usil architecture | Richard Leon    | Luis Huertas | 17-03-2022 | Version 0.0.2 released |

## Redactors

| redactor     | last updated |
| :----------- | ------------ |
| Luis Huertas | 14 Mar 2022  |
