# Delete action: Functional document

| app          | feature id  | feature type | feature name  |
| :----------- | ----------- | :----------- | :------------ |
| eventhos-web | feature_028 | web          | delete action |

An admin can delete an action

## Authentication

-####LINK/REPLACE####-

## Full functional video

:video_camera: [full video](https://drive.google.com/file/d/1S74XIfJQhYWl5y-eL1sTjSVxkuPKacV-/view)

### Authorization

Video timestamp: [0:08](https://drive.google.com/file/d/1S74XIfJQhYWl5y-eL1sTjSVxkuPKacV-/view?t=8s)

| Role  | Option | Type |
| :---- | :----- | :--- |
| admin | `*`    | web  |

### User UI Flow

Video timestamp: [0:35](https://drive.google.com/file/d/1S74XIfJQhYWl5y-eL1sTjSVxkuPKacV-/view?t=35s)

| Local                                    |
| ---------------------------------------- |
| `http://localhost:4200/dashboard/action` |

### Flow chart

Video timestamp: [0:55](https://drive.google.com/file/d/1S74XIfJQhYWl5y-eL1sTjSVxkuPKacV-/view?t=55s)

<!-- @startuml
start
:User wants to delete an action;
:User goes to the actions page in the eventhos platform;
:In the actions table the users clicks on the delete button in one of the rows;
:Pop up with a confirmation message appears;
switch(User uses one of the action buttons)
case(Clicks on the cancel button)
:Closes the pop-up;
stop
case(Clicks on the delete button)
:The end point to delete an action is called;
if(returns an error) then(yes)
:Shows error message;
stop
endif
:Closes the pop-up;
:Actions list gets updated;
stop
endswitch
@enduml -->

![flow-diagram](https://drive.google.com/uc?export=view&id=1TtcQP9OOQsIERnYq4bijcC9Sd0Q8Nwyl)

## Change history

Ticket/Issues or a some id related to the project

| Stakeholder       | Project Manager | Team         | Date       | Description            |
| :---------------- | :-------------- | :----------- | :--------- | :--------------------- |
| usil architecture | Richard Leon    | Luis Huertas | 17-03-2022 | Version 0.0.2 released |

## Redactors

| redactor     | last updated |
| :----------- | ------------ |
| Luis Huertas | 14 Mar 2020  |
