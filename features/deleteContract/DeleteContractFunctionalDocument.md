# Delete contract: Functional document

| app          | feature id  | feature type | feature name    |
| :----------- | ----------- | :----------- | :-------------- |
| eventhos-web | feature_031 | web          | delete contract |

An admin can delete a contract.

## Authentication

-####LINK/REPLACE####-

## Full functional video

:video_camera: [full video](https://drive.google.com/file/d/1qIbPbAyvJ3jP_o4VebvEbX0m6ZZedZRT/view)

### Authorization

Video timestamp: [0:08](https://drive.google.com/file/d/1qIbPbAyvJ3jP_o4VebvEbX0m6ZZedZRT/view?t=8s)

| Role  | Option | Type |
| :---- | :----- | :--- |
| admin | `*`    | web  |

### User UI Flow

Video timestamp: [0:30](https://drive.google.com/file/d/1qIbPbAyvJ3jP_o4VebvEbX0m6ZZedZRT/view?t=30s)

| Local                                      |
| ------------------------------------------ |
| `http://localhost:4200/dashboard/contract` |

### Flow chart

Video timestamp: [1:00](https://drive.google.com/file/d/1qIbPbAyvJ3jP_o4VebvEbX0m6ZZedZRT/view?t=1m)

<!--@startuml
start
:User wants to delete a contract;
:User goes to the contracts page in the eventhos platform;
:In the contracts table the users clicks on the delete button in one of the rows;
:Pop up with a confirmation message appears;
switch(User uses one of the action buttons)
case(Clicks on the cancel button)
:Closes the pop-up;
stop
case(Clicks on the delete button)
:The end point to delete a contract is called;
if(returns an error) then(yes)
:Shows error message;
stop
endif
:Closes the pop-up;
:contracts list gets updated;
stop
endswitch
@enduml-->

![flow-diagram](https://drive.google.com/uc?export=view&id=1saScUi3IVS4sJrXQWD7JQtNGxnAzZliV)

## Change history

Ticket/Issues or a some id related to the project

| Stakeholder       | Project Manager | Team         | Date       | Description            |
| :---------------- | :-------------- | :----------- | :--------- | :--------------------- |
| usil architecture | Richard Leon    | Luis Huertas | 17-03-2022 | Version 0.0.2 released |

## Redactors

| redactor     | last updated |
| :----------- | ------------ |
| Luis Huertas | 14 Mar 2020  |
