# Create role: Functional document

| app          | feature id  | feature type | feature name     |
| :----------- | ----------- | :----------- | :--------------- |
| eventhos-web | feature_005 | web          | create role form |

An admin creates an user.

## Authentication

-####LINK/REPLACE####-

## Full functional video

:video_camera: [full video](https://drive.google.com/file/d/1zXjhgqy8EJgBfjaCx4_hzmacPII8chpQ/view)

### Authorization

Video timestamp: [0:08](https://drive.google.com/file/d/1zXjhgqy8EJgBfjaCx4_hzmacPII8chpQ/view?t=8s)

| Role  | Option | Type |
| :---- | :----- | :--- |
| admin | `*`    | web  |

### User UI Flow

Video timestamp: [0:35](https://drive.google.com/file/d/1zXjhgqy8EJgBfjaCx4_hzmacPII8chpQ/view?t=35s)

| Local                                        |
| -------------------------------------------- |
| `http://localhost:4200/dashboard/auth/users` |

### Flow chart

Video timestamp: [0:50](https://drive.google.com/file/d/1zXjhgqy8EJgBfjaCx4_hzmacPII8chpQ/view?t=50s)

<!-- @startuml
start
:User wants to create an user;
:User goes to the users page in the eventhos plataform;
:User clicks in the add user button;
:Pop up with the form appears;
repeat :User fills in the input fields in the form;
repeat:User selects one role;
:User presses the + button to add the role to the list;
repeat while (Add other role) is (yes) not (no)
if(user wants to remove a role from the list) then (yes)
repeat:User selects one role;
:User presses the - button to remove a role from the list;
repeat while (Remove other role) is (yes) not (no)
endif
:All inputs get validated;
backward: Show error message;
repeat while (Form is valid) is (no) not (yes)
switch(User uses one of the action buttons)
case(Clicks on the cancel button)
:Closes the pop-up;
stop
case(Clicks on the create button)
:User clicks on the create system button;
:The end point to create an user is called;
if(return an error) then(yes)
:Shows error message;
else (no)
:Users list gets updated;
endif
stop
endswitch
@enduml -->

![flow-diagram](https://drive.google.com/uc?export=view&id=1YO_w0dxRMmMjocZeYJFveN8GQ74MRHhT)

## Change history

Ticket/Issues or a some id related to the project

| Stakeholder       | Project Manager | Team         | Date       | Description            |
| :---------------- | :-------------- | :----------- | :--------- | :--------------------- |
| usil architecture | Richard Leon    | Luis Huertas | 17-03-2022 | Version 0.0.2 released |

## Redactors

| redactor     | last updated |
| :----------- | ------------ |
| Luis Huertas | 14 Mar 2022  |
