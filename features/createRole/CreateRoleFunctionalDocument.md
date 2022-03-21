# Create role: Functional document

| app          | feature id  | feature type | feature name     |
| :----------- | ----------- | :----------- | :--------------- |
| eventhos-web | feature_003 | web          | create role form |

An admin creates a subject role.

## Authentication

-####LINK/REPLACE####-

## Full functional video

:video_camera: [full video](https://drive.google.com/file/d/1ieezw4O4mawsf19hq5d2S3Cr6tznN-WJ/view)

### Authorization

Video timestamp: [0:08](https://drive.google.com/file/d/1ieezw4O4mawsf19hq5d2S3Cr6tznN-WJ/view?t=8s)

| Role  | Option | Type |
| :---- | :----- | :--- |
| admin | `*`    | web  |

### User UI Flow

Video timestamp: [0:25](https://drive.google.com/file/d/1ieezw4O4mawsf19hq5d2S3Cr6tznN-WJ/view?t=25s)

| Local                                        |
| -------------------------------------------- |
| `http://localhost:4200/dashboard/auth/roles` |

### Flow chart

Video timestamp: [0:50](https://drive.google.com/file/d/1ieezw4O4mawsf19hq5d2S3Cr6tznN-WJ/view?t=50s)

<!-- start
:User wants to create a role;
:User goes to the roles page in the eventhos platform;
:User clicks in the add role button;
:Pop up with the form appears;
repeat :User fills in the role identifier;
repeat :In the form the users selects one application resource;
 :A list with the options of the applications resource appears;
 repeat :The users check or uncheck one of the options;
 repeat while (Users want to add or remove more options) is (yes) not (no)
 repeat while (Users wants to select other application resource) is (yes) not (no)
:All inputs get validated;
backward: Show error message;
repeat while (Form is valid) is (no) not (yes)
switch(User uses one of the action buttons)
case(Clicks on the cancel button)
:Closes the pop-up;
stop
case(Clicks on the create button)
:User clicks on the create role button;
:The end point to create a role is called;
if(return an error) then(yes)
:Shows error message;
else (no)
:Pop-up is closed;
:Roles list gets updated;
endif
stop
endswitch
@enduml  -->

![flow-diagram](https://drive.google.com/uc?export=view&id=1JDEGbkL5hWT7kFni5gOriwZDDz7AkwCx)

## Change history

Ticket/Issues or a some id related to the project

| Stakeholder       | Project Manager | Team         | Date       | Description            |
| :---------------- | :-------------- | :----------- | :--------- | :--------------------- |
| usil architecture | Richard Leon    | Luis Huertas | 17-03-2022 | Version 0.0.2 released |

## Redactors

| redactor     | last updated |
| :----------- | ------------ |
| Luis Huertas | 14 Mar 2020  |
