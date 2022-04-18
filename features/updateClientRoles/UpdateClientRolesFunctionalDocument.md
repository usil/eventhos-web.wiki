# Update client roles: Functional document

| app          | feature id  | feature type | feature name             |
| :----------- | ----------- | :----------- | :----------------------- |
| eventhos-web | feature_009 | web          | update client roles form |

An admin updates the roles of a client.

## Authentication

-####LINK/REPLACE####-

## Full functional video

:video_camera: [full video](https://drive.google.com/file/d/15mQ-_XCErP3tHvUKIkq4_hi_SJMRvYlJ/view)

### Authorization

Video timestamp: [0:08](https://drive.google.com/file/d/15mQ-_XCErP3tHvUKIkq4_hi_SJMRvYlJ/view?t=8s)

| Role  | Option | Type |
| :---- | :----- | :--- |
| admin | `*`    | web  |

### User UI Flow

Video timestamp: [0:38](https://drive.google.com/file/d/15mQ-_XCErP3tHvUKIkq4_hi_SJMRvYlJ/view?t=38s)

| Local                                |
| ------------------------------------ |
| `http://localhost:4200/auth/clients` |

### Flow chart

Video timestamp: [0:55](https://drive.google.com/file/d/15mQ-_XCErP3tHvUKIkq4_hi_SJMRvYlJ/view?t=55s)

<!-- @startuml
start
:User wants to update the roles of one client;
:User goes to the clients page in the eventhos platform;
:User clicks on the update roles button in one of the table rows;
:A pop-up appears with a form to update the client roles;
repeat :Users select a role;
:User clicks on the + button;
:Role gets added to the roles list;
repeat while (User wants to add more roles) is (yes) not (no)
if (user wants to remove a role from the list?) then (yes)
repeat :User clicks on the - button;
:Role gets removed from the list;
repeat while (User wants and can remove roles from the list?) is (yes) not (no)
endif
switch(The user clicks one of the action buttons)
 case(the users presses the cancel button)
  :Pop up is closed;
  stop
 case(the users presses the update button)
  :The update client roles end point is called;
 if(return an error) then (yes)
  :Shows error message;
  stop
 else (no)
  :Pop up is closed;
  :Clients list is updated;
  stop
 endif
 endswitch
@enduml  -->

![flow-diagram](https://drive.google.com/uc?export=view&id=1ILoD3zHmSBjoYNtUu7TN6JLGhE2aKP57)

## Change history

Ticket/Issues or a some id related to the project

| Stakeholder       | Project Manager | Team         | Date       | Description            |
| :---------------- | :-------------- | :----------- | :--------- | :--------------------- |
| usil architecture | Richard Leon    | Luis Huertas | 17-03-2022 | Version 0.0.2 released |

## Redactors

| redactor     | last updated |
| :----------- | ------------ |
| Luis Huertas | 14 Mar 2022  |
