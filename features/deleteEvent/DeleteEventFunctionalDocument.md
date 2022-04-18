# Delete event: Functional document

| app          | feature id  | feature type | feature name |
| :----------- | ----------- | :----------- | :----------- |
| eventhos-web | feature_025 | web          | delete event |

An admin can delete an event.

## Authentication

-####LINK/REPLACE####-

## Full functional video

:video_camera: [full video](https://drive.google.com/file/d/1LF6EV9BPjdZ_26zDZ72vbf0w8mB8_Ci6/view)

### Authorization

Video timestamp: [0:08](https://drive.google.com/file/d/1LF6EV9BPjdZ_26zDZ72vbf0w8mB8_Ci6/view?t=8s)

| Role  | Option | Type |
| :---- | :----- | :--- |
| admin | `*`    | web  |

### User UI Flow

Video timestamp: [0:35](https://drive.google.com/file/d/1LF6EV9BPjdZ_26zDZ72vbf0w8mB8_Ci6/view?t=35s)

| Local                                   |
| --------------------------------------- |
| `http://localhost:4200/dashboard/event` |

### Flow chart

Video timestamp: [1:00](https://drive.google.com/file/d/1LF6EV9BPjdZ_26zDZ72vbf0w8mB8_Ci6/view?t=1m)

<!-- @startuml
start
:User wants to delete an event;
:User goes to the events page in the eventhos platform;
:In the events table the users clicks on the delete button in one of the rows;
:Pop up with a confirmation message appears;
switch(User uses one of the action buttons)
case(Clicks on the cancel button)
:Closes the pop-up;
stop
case(Clicks on the delete button)
:The end point to delete an event is called;
if(returns an error) then(yes)
:Shows error message;
stop
endif
:Closes the pop-up;
:events list gets updated;
stop
endswitch
@enduml -->

![flow-diagram](https://drive.google.com/uc?export=view&id=1nXHzQZpOt5o4V74IT0b6-HFg8A4bDWqP)

## Change history

Ticket/Issues or a some id related to the project

| Stakeholder       | Project Manager | Team         | Date       | Description            |
| :---------------- | :-------------- | :----------- | :--------- | :--------------------- |
| usil architecture | Richard Leon    | Luis Huertas | 17-03-2022 | Version 0.0.2 released |

## Redactors

| redactor     | last updated |
| :----------- | ------------ |
| Luis Huertas | 14 Mar 2022  |
