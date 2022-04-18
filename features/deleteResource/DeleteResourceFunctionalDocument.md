# Delete application resource: Functional document

| app          | feature id  | feature type | feature name                |
| :----------- | ----------- | :----------- | :-------------------------- |
| eventhos-web | feature_015 | web          | delete application resource |

An admin can delete an application resource.

## Authentication

-####LINK/REPLACE####-

## Full functional video

[full video](https://drive.google.com/file/d/1XmdVmFSdGZTbu7P4JNgMP2au7sXovam_/view)

### Authorization

Video timestamp: [0:08](https://drive.google.com/file/d/1XmdVmFSdGZTbu7P4JNgMP2au7sXovam_/view?t=8s)

| Role  | Option | Type |
| :---- | :----- | :--- |
| admin | `*`    | web  |

### User UI Flow

Video timestamp: [0:30](https://drive.google.com/file/d/1XmdVmFSdGZTbu7P4JNgMP2au7sXovam_/view?t=30s)

| Local                                   |
| --------------------------------------- |
| `http://localhost:4200/dashboard/event` |

### Flow chart

Video timestamp: [0:45](https://drive.google.com/file/d/1XmdVmFSdGZTbu7P4JNgMP2au7sXovam_/view?t=45s)

<!-- @startuml
start
:User wants to delete an application resource;
:User goes to the application resources page in the eventhos platform;
:In the application resources table the users clicks on the delete button in one of the rows;
:Pop up with a confirmation message appears;
switch(User uses one of the action buttons)
case(Clicks on the cancel button)
:Closes the pop-up;
stop
case(Clicks on the delete button)
:The end point to delete an application resource is called;
if(returns an error) then(yes)
:Shows error message;
stop
endif
:Closes the pop-up;
:application resources list gets updated;
stop
endswitch
@enduml -->

![flow-diagram](https://drive.google.com/uc?export=view&id=1_lm3bJIoR1wGatd-9jF0JDnlWIk6vKtQ)

## Change history

Ticket/Issues or a some id related to the project

| Stakeholder       | Project Manager | Team         | Date       | Description            |
| :---------------- | :-------------- | :----------- | :--------- | :--------------------- |
| usil architecture | Richard Leon    | Luis Huertas | 17-03-2022 | Version 0.0.2 released |

## Redactors

| redactor     | last updated |
| :----------- | ------------ |
| Luis Huertas | 14 Mar 2022  |
