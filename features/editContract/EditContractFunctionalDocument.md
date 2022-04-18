# Edit contract: Functional document

| app          | feature id  | feature type | feature name       |
| :----------- | ----------- | :----------- | :----------------- |
| eventhos-web | feature_030 | web          | edit contract form |

An admin edits a contract.

## Authentication

-####LINK/REPLACE####-

## Full functional video

:video_camera: [full video](https://drive.google.com/file/d/1PzwSkY7pJVjChEH0XG-LnvAoisxjqDkY/view)

### Authorization

Video timestamp: [0:08](https://drive.google.com/file/d/1PzwSkY7pJVjChEH0XG-LnvAoisxjqDkY/view?t=8s)

| Role  | Option | Type |
| :---- | :----- | :--- |
| admin | `*`    | web  |

### User UI Flow

Video timestamp: [0:25](https://drive.google.com/file/d/1PzwSkY7pJVjChEH0XG-LnvAoisxjqDkY/view?t=30s)

| Local                                      |
| ------------------------------------------ |
| `http://localhost:4200/dashboard/contract` |

### Flow chart

Video timestamp: [0:43](https://drive.google.com/file/d/1PzwSkY7pJVjChEH0XG-LnvAoisxjqDkY/view?t=43s)

<!-- @startuml
start
 :User wants to edit one contract;
 :User goes to the contracts page in eventhos platform;
 :In the contracts table list the user clicks on the edit button in one of the rows;
 :A pop up with the form to update the contract appears;
 repeat :The user fills in the form;
 :The form values get validated;
 repeat while (All of the inputs are valid) is (no) not (yes)
 switch(The user clicks one of the action buttons)
 case(the users presses the cancel button)
  :Pop up is closed;
  stop
 case(the users presses the update button)
  :The update contract end point is called;
 if(return an error) then (yes)
  :Shows error message;
  stop
 else (no)
  :Pop up is closed;
  :contracts list is updated;
  stop
 endif
 endswitch
@enduml -->

![flow-diagram](https://drive.google.com/uc?export=view&id=1LaZy_d97j18Yr4GEBHWWSLYHRWlqj0QL)

## Change history

Ticket/Issues or a some id related to the project

| Stakeholder       | Project Manager | Team         | Date       | Description            |
| :---------------- | :-------------- | :----------- | :--------- | :--------------------- |
| usil architecture | Richard Leon    | Luis Huertas | 17-03-2022 | Version 0.0.2 released |

## Redactors

| redactor     | last updated |
| :----------- | ------------ |
| Luis Huertas | 14 Mar 2022  |
