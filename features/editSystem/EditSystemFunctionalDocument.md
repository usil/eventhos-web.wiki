# Edit system: Functional document

| app          | feature id  | feature type | feature name     |
| :----------- | ----------- | :----------- | :--------------- |
| eventhos-web | feature_021 | web          | edit system form |

An admin edits a system.

## Authentication

-####LINK/REPLACE####-

## Full functional video

:video_camera: [full video](https://drive.google.com/file/d/1tF9bBnN4ulK0XCnUh2soQiCKmyDsFC2m/view)

### Authorization

Video timestamp: [0:08](https://drive.google.com/file/d/1tF9bBnN4ulK0XCnUh2soQiCKmyDsFC2m/view?t=8s)

| Role  | Option | Type |
| :---- | :----- | :--- |
| admin | `*`    | web  |

### User UI Flow

Video timestamp: [0:25](https://drive.google.com/file/d/1tF9bBnN4ulK0XCnUh2soQiCKmyDsFC2m/view?t=25s)

| Local                                    |
| ---------------------------------------- |
| `http://localhost:4200/dashboard/system` |

### Flow chart

Video timestamp: [0:44](https://drive.google.com/file/d/1tF9bBnN4ulK0XCnUh2soQiCKmyDsFC2m/view?t=44s)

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

![flow-diagram](https://drive.google.com/uc?export=view&id=1-_NNfAaZFqTGLuq0VFNmMxbZ9l6u3fvb)

## Change history

Ticket/Issues or a some id related to the project

| Stakeholder       | Project Manager | Team         | Date       | Description            |
| :---------------- | :-------------- | :----------- | :--------- | :--------------------- |
| usil architecture | Richard Leon    | Luis Huertas | 17-03-2022 | Version 0.0.2 released |

## Redactors

| redactor     | last updated |
| :----------- | ------------ |
| Luis Huertas | 14 Mar 2022  |
