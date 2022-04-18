# View and edit event contracts order: Functional document

| app          | feature id  | feature type | feature name                        |
| :----------- | ----------- | :----------- | :---------------------------------- |
| eventhos-web | feature_033 | web          | view and edit event contracts order |

An admin updates the roles of a user.

## Authentication

-####LINK/REPLACE####-

## Full functional video

:video_camera: [full video](https://drive.google.com/file/d/1eGe2dmn5CaMILL2qkjI30sYK1uFpe55S/view)

### Authorization

Video timestamp: [0:10](https://drive.google.com/file/d/1eGe2dmn5CaMILL2qkjI30sYK1uFpe55S/view?t=10s)

| Role  | Option | Type |
| :---- | :----- | :--- |
| admin | `*`    | web  |

### User UI Flow

Video timestamp: [0:31](https://drive.google.com/file/d/1eGe2dmn5CaMILL2qkjI30sYK1uFpe55S/view?t=31s)

| Local                              |
| ---------------------------------- |
| `http://localhost:4200/auth/event` |

### Flow chart

Video timestamp: [0:52](https://drive.google.com/file/d/1eGe2dmn5CaMILL2qkjI30sYK1uFpe55S/view?t=52s)

<!-- @startuml
start
:User wants to view and/or modify the order of the contracts of an event;
:User goes to the events page in the eventhos platform;
:User clicks on the View Contracts button in one of the rows of the events table;
:A pop-up with the contracts list appears;
if(User does not want to edit the order) then (yes)
:Users clicks on the close button;
:Pop-up disappears;
stop
endif
repeat :User wants to change a contract order;
:User edits the order input;
repeat while(User wants to edit other contract order)
:User clicks on the update button;
:The update contracts order gets called;
if(returns an error) then (yes)
  :Shows error message;
  stop
 else (no)
  :Pop up is closed;
  stop
 endif
@enduml  -->

![flow-diagram](https://drive.google.com/uc?export=view&id=1FWaIvat0EaNettt8fO5XNLGPdHNiBLbK)

## Change history

Ticket/Issues or a some id related to the project

| Stakeholder       | Project Manager | Team         | Date       | Description                    |
| :---------------- | :-------------- | :----------- | :--------- | :----------------------------- |
| usil architecture | Richard Leon    | Luis Huertas | 14-04-2022 | Sync contracts execution added |

## Redactors

| redactor     | last updated |
| :----------- | ------------ |
| Luis Huertas | 13 Apr 2022  |
