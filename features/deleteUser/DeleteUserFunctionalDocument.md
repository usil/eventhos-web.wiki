# Delete user: Functional document

| app          | feature id  | feature type | feature name |
| :----------- | ----------- | :----------- | :----------- |
| eventhos-web | feature_018 | web          | delete user  |

An admin can delete a user.

## Authentication

-####LINK/REPLACE####-

## Full functional video

:video_camera: [full video](https://drive.google.com/file/d/1QKH5JE7j4OMeBMHvnfuHc1vFkho4qb51/view)

### Authorization

Video timestamp: [0:08](https://drive.google.com/file/d/1QKH5JE7j4OMeBMHvnfuHc1vFkho4qb51/view?t=8s)

| Role  | Option | Type |
| :---- | :----- | :--- |
| admin | `*`    | web  |

### User UI Flow

Video timestamp: [0:25](https://drive.google.com/file/d/1QKH5JE7j4OMeBMHvnfuHc1vFkho4qb51/view?t=35s)

| Local                                   |
| --------------------------------------- |
| `http://localhost:4200/dashboard/users` |

### Flow chart

Video timestamp: [1:00](https://drive.google.com/file/d/1QKH5JE7j4OMeBMHvnfuHc1vFkho4qb51/view?t=1m)

<!-- @startuml
start
:User wants to delete a user;
:User goes to the users page in the eventhos platform;
:In the users table the users clicks on the delete button in one of the rows;
:Pop up with a confirmation message appears;
switch(User uses one of the action buttons)
case(Clicks on the cancel button)
:Closes the pop-up;
stop
case(Clicks on the delete button)
:The end point to delete a user is called;
if(returns an error) then(yes)
:Shows error message;
stop
endif
:Closes the pop-up;
:users list gets updated;
stop
endswitch
@enduml  -->

![flow-diagram](https://drive.google.com/uc?export=view&id=13eTi4ba1dhpVI7Q9QoVrCJW6A8IV2pLE)

## Change history

Ticket/Issues or a some id related to the project

| Stakeholder       | Project Manager | Team         | Date       | Description            |
| :---------------- | :-------------- | :----------- | :--------- | :--------------------- |
| usil architecture | Richard Leon    | Luis Huertas | 17-03-2022 | Version 0.0.2 released |

## Redactors

| redactor     | last updated |
| :----------- | ------------ |
| Luis Huertas | 14 Mar 2022  |
