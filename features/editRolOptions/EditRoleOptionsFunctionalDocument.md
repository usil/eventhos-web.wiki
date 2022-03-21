# Edit role options: Functional document

| app          | feature id  | feature type | feature name           |
| :----------- | ----------- | :----------- | :--------------------- |
| eventhos-web | feature_007 | web          | edit role options form |

An admin add or removes security options of a role.

## Authentication

-####LINK/REPLACE####-

## Full functional video

:video_camera: [full video](https://drive.google.com/file/d/1qXd-0iEeEQSFegfTKXRsGYsZCyOAzTDh/view)

### Authorization

Video timestamp: [0:08](https://drive.google.com/file/d/1qXd-0iEeEQSFegfTKXRsGYsZCyOAzTDh/view?t=8s)

| Role  | Option | Type |
| :---- | :----- | :--- |
| admin | `*`    | web  |

### User UI Flow

Video timestamp: [0:35](https://drive.google.com/file/d/1qXd-0iEeEQSFegfTKXRsGYsZCyOAzTDh/view?t=35s)

| Local                                        |
| -------------------------------------------- |
| `http://localhost:4200/dashboard/auth/roles` |

### Flow chart

Video timestamp: [1:00](https://drive.google.com/file/d/1qXd-0iEeEQSFegfTKXRsGYsZCyOAzTDh/view?t=1m)

<!-- @startuml
start
 :User wants to edit the security options of one role;
 :User goes to the eventhos roles page;
 :User clicks on the options button in one of the rows of the roles table;
 :A pop-up with the form to edit the options appears;
 repeat
 repeat :In the form the users selects one application resource;
 :A list with the options of the applications resource appears;
 repeat :The users check or uncheck one of the options;
 repeat while (Users want to add or remove more options) is (yes) not (no)
 repeat while (Users wants to select other application resource) is (yes) not (no)
 switch(Users uses one of the actions buttons)
 case(User clicks on cancel)
 :The pop-up closes;
 stop
 case(User clicks on update)
 :The endpoint to edit the security options is called;
 endswitch
 backward: Show error message;
 repeat while (The eventhos platform receives an error) is (yes) not (no)
 :The pop-up closes;
 :Roles list gets updated;
@enduml -->

![flow-diagram](https://drive.google.com/uc?export=view&id=1Hh1jdIkqAMX1SHUiKtG7SW4jZPDI_N2_)

## Change history

Ticket/Issues or a some id related to the project

| Stakeholder       | Project Manager | Team         | Date       | Description            |
| :---------------- | :-------------- | :----------- | :--------- | :--------------------- |
| usil architecture | Richard Leon    | Luis Huertas | 17-03-2022 | Version 0.0.2 released |

## Redactors

| redactor     | last updated |
| :----------- | ------------ |
| Luis Huertas | 14 Mar 2020  |
