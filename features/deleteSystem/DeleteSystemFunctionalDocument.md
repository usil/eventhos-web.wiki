# Delete system: Functional document

| app          | feature id  | feature type | feature name  |
| :----------- | ----------- | :----------- | :------------ |
| eventhos-web | feature_022 | web          | delete system |

An admin can delete a system.

## Authentication

-####LINK/REPLACE####-

## Full functional video

:video_camera: [full video](https://drive.google.com/file/d/1FG-L_XdFW2aMF8xmbz7u8BxW1gYPPUfO/view)

### Authorization

Video timestamp: [0:08](https://drive.google.com/file/d/1FG-L_XdFW2aMF8xmbz7u8BxW1gYPPUfO/view?t=8s)

| Role  | Option | Type |
| :---- | :----- | :--- |
| admin | `*`    | web  |

### User UI Flow

Video timestamp: [0:30](https://drive.google.com/file/d/1FG-L_XdFW2aMF8xmbz7u8BxW1gYPPUfO/view?t=30s)

| Local                                    |
| ---------------------------------------- |
| `http://localhost:4200/dashboard/system` |

### Flow chart

Video timestamp: [0:55](https://drive.google.com/file/d/1FG-L_XdFW2aMF8xmbz7u8BxW1gYPPUfO/view?t=55s)

<!-- @startuml
start
:User wants to delete a system;
:User goes to the systems page in the eventhos platform;
:In the systems table the users clicks on the delete button in one of the rows;
:Pop up with a confirmation message appears;
switch(User uses one of the action buttons)
case(Clicks on the cancel button)
:Closes the pop-up;
stop
case(Clicks on the delete button)
:The end point to delete a system is called;
if(returns an error) then(yes)
:Shows error message;
stop
endif
:Closes the pop-up;
:systems list gets updated;
stop
endswitch
@enduml -->

![flow-diagram](https://drive.google.com/uc?export=view&id=1TtCr3LB10Dj27XtbYivrVBU1NlVHiiuE)

## Change history

Ticket/Issues or a some id related to the project

| Stakeholder       | Project Manager | Team         | Date       | Description            |
| :---------------- | :-------------- | :----------- | :--------- | :--------------------- |
| usil architecture | Richard Leon    | Luis Huertas | 17-03-2022 | Version 0.0.2 released |

## Redactors

| redactor     | last updated |
| :----------- | ------------ |
| Luis Huertas | 14 Mar 2022  |
