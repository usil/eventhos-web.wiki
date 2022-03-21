# Create client: Functional document

| app          | feature id  | feature type | feature name       |
| :----------- | ----------- | :----------- | :----------------- |
| eventhos-web | feature_004 | web          | create client form |

An admin creates a client.

## Authentication

-####LINK/REPLACE####-

## Full functional video

:video_camera: [full video](https://drive.google.com/file/d/11xwZwWMkSJe3rB3YNM93lt3LIiXa3-Xb/view)

### Authorization

Video timestamp: [0:10](https://drive.google.com/file/d/11xwZwWMkSJe3rB3YNM93lt3LIiXa3-Xb/view?t=10s)

| Role  | Option | Type |
| :---- | :----- | :--- |
| admin | `*`    | web  |

### User UI Flow

Video timestamp: [0:40](https://drive.google.com/file/d/11xwZwWMkSJe3rB3YNM93lt3LIiXa3-Xb/view?t=40s)

| Local                                          |
| ---------------------------------------------- |
| `http://localhost:4200/dashboard/auth/clients` |

### Flow chart

Video timestamp: [1:00](https://drive.google.com/file/d/11xwZwWMkSJe3rB3YNM93lt3LIiXa3-Xb/view?t=1m)

<!-- @startuml
start
:User want to create a client;
:User go to the clients page;
:User clicks on the add client button;
:Pop-up appears;
:User fills up the name, description and identifier inputs;
repeat
:Users select a role;
:User clicks on the + button;
:Role gets added to the roles list;
repeat while (User wants to add more roles) is (yes) not (no)
repeat
if (user wants to remove roles from the list?) then (yes)
:User clicks on the - button;
:Role gets removed from the list;
endif
repeat while (User wants and can remove roles from the list?) is (yes) not (no)
if(User wants to create the client with a long live token?) then (yes)
:User checks the long live token checkbox;
else (no)
:User leaves the checkbox unchecked;
endif
:All of the inputs get validated;
if(validation failed) then (yes)
stop
endif
switch (User uses one of the action buttons)
case (Clicks on the create button)
:Create client end point is called;
if (return an error) then (yes)
:Shows the error message;
stop
else (no)
:Closes the pop-up and opends another one;
if (Long live token checkbox was checked) then (yes)
:The pop-up has 3 fields, access token, client secret and client id;

else (no)
:The pop-up has 2 fields, client secret and client id;

endif
endif
stop
case (Clicks on the cancel button)
:Pop-up is closed;
stop
endswitch
@enduml -->

![flow-diagram](https://drive.google.com/uc?export=view&id=1EfiE8g_DbPGDUvjuVwNJNulRVFc1oQ4z)

## Change history

Ticket/Issues or a some id related to the project

| Stakeholder       | Project Manager | Team         | Date       | Description            |
| :---------------- | :-------------- | :----------- | :--------- | :--------------------- |
| usil architecture | Richard Leon    | Luis Huertas | 17-03-2022 | Version 0.0.2 released |

## Redactors

| redactor     | last updated |
| :----------- | ------------ |
| Luis Huertas | 14 Mar 2020  |
