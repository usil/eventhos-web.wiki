# User login: Functional document

| app          | feature id  | feature type | feature name |
| :----------- | ----------- | :----------- | :----------- |
| eventhos-web | feature_001 | web          | login form   |

Login with an username and a password into the eventhos platform.

## Authentication

-####LINK/REPLACE####-

## Full functional video

:video_camera: [full video](https://drive.google.com/file/d/1MLHy-iYAa7KIhrvOOzFh6vSu_G9t57oa/view)

### Authorization

No authorization required.

### User UI Flow

Video timestamp: [0:20](https://drive.google.com/file/d/1MLHy-iYAa7KIhrvOOzFh6vSu_G9t57oa/view?t=20s)

| Local                         |
| ----------------------------- |
| `http://localhost:4200/login` |

### Flow chart

Video timestamp: [0:35](https://drive.google.com/file/d/1MLHy-iYAa7KIhrvOOzFh6vSu_G9t57oa/view?t=35s)

<!-- @startuml
start
 :User wants to edit one system;
 :User goes to the systems page in eventhos platform;
 :In the systems table list the user clicks on the edit button in one of the rows;
 :A pop up with the form to update the system appears;
 repeat :The user fills in the form;
 :The form values get validated;
 repeat while (All of the inputs are valid) is (no) not (yes)
 switch(The user clicks one of the action buttons)
 case(the users presses the cancel button)
  :Pop up is closed;
  stop
 case(the users presses the update button)
  :The update system end point is called;
 if(return an error) then (yes)
  :Shows error message;
  stop
 else (no)
  :Pop up is closed;
  :systems list is updated;
  stop
 endif
 endswitch
@enduml -->

![flow-diagram](https://drive.google.com/uc?export=view&id=1FYxx79liUDjHLZU16x3SJwvqEGuFrhJK)

## Change history

Ticket/Issues or a some id related to the project

| Stakeholder       | Project Manager | Team         | Date       | Description            |
| :---------------- | :-------------- | :----------- | :--------- | :--------------------- |
| usil architecture | Richard Leon    | Luis Huertas | 17-03-2022 | Version 0.0.2 released |

## Redactors

| redactor     | last updated |
| :----------- | ------------ |
| Luis Huertas | 14 Mar 2022  |
