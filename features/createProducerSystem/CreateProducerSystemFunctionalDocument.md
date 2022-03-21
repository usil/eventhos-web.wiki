# Create producer system: Functional document

| app          | feature id  | feature type | feature name                |
| :----------- | ----------- | :----------- | :-------------------------- |
| eventhos-web | feature_019 | web          | create producer system form |

An admin creates a producer system

## Authentication

-####LINK/REPLACE####-

## Full functional video

:video_camera: [full video](https://drive.google.com/file/d/1zgWC2tiydBPKu1sfOMA4-o7xffJxHv-K/view)

### Authorization

Video timestamp: [0:08](https://drive.google.com/file/d/1zgWC2tiydBPKu1sfOMA4-o7xffJxHv-K/view?t=8s)

| Role  | Option | Type |
| :---- | :----- | :--- |
| admin | `*`    | web  |

### User UI Flow

Video timestamp: [0:30](https://drive.google.com/file/d/1zgWC2tiydBPKu1sfOMA4-o7xffJxHv-K/view?t=30s)

| Local                                    |
| ---------------------------------------- |
| `http://localhost:4200/dashboard/system` |

### Flow chart

Video timestamp: [0:50](https://drive.google.com/file/d/1zgWC2tiydBPKu1sfOMA4-o7xffJxHv-K/view?t=50s)

<!-- @startuml
start
:User want to create a producer system;
:User goes to the systems page in the eventhos plataform;
repeat :User fills up the name, type and description inputs;
:In the system class the users selects producer;
:All inputs get validated;
backward: Show error message;
repeat while (Form is valid) is (no) not (yes)
:User clicks on the create system button;
:The end point to create a producer system is called;
if(return an error) then(yes)
:Shows error message;
else (no)
:Systems list gets updated;
endif
stop
@enduml -->

![flow-diagram](https://drive.google.com/uc?export=view&id=1eFuyWJmY06kroIyyE5wJmT_DwzV4P0qe)

## Change history

Ticket/Issues or a some id related to the project

| Stakeholder       | Project Manager | Team         | Date       | Description            |
| :---------------- | :-------------- | :----------- | :--------- | :--------------------- |
| usil architecture | Richard Leon    | Luis Huertas | 17-03-2022 | Version 0.0.2 released |

## Redactors

| redactor     | last updated |
| :----------- | ------------ |
| Luis Huertas | 14 Mar 2020  |
