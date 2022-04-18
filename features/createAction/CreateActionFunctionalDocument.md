# Create action: Functional document

| app          | feature id  | feature type | feature name       |
| :----------- | ----------- | :----------- | :----------------- |
| eventhos-web | feature_026 | web          | create action form |

An admin can create an action.

## Authentication

-####LINK/REPLACE####-

## Full functional video

:video_camera: [full video](https://drive.google.com/file/d/1Zp67_Mxb1N__oD2jsvMUPH3XnAy4r215/view)

### Authorization

Video timestamp: [0:07](https://drive.google.com/file/d/1Zp67_Mxb1N__oD2jsvMUPH3XnAy4r215/view?t=7s)

| Role  | Option | Type |
| :---- | :----- | :--- |
| admin | `*`    | web  |

### User UI Flow

Video timestamp: [0:20](https://drive.google.com/file/d/1Zp67_Mxb1N__oD2jsvMUPH3XnAy4r215/view?t=20s)

| Local                                    |
| ---------------------------------------- |
| `http://localhost:4200/dashboard/action` |

### Flow chart

Video timestamp: [1:00](https://drive.google.com/file/d/1Zp67_Mxb1N__oD2jsvMUPH3XnAy4r215/view?t=1m)

<!-- @startuml
!theme vibrant
start
 :User wants to create a new action;
 :User goes to the create action form;
 :User fills up the basic action information form;
 :User fills up the http configuration form;
switch(Selected Method)
 case(Method is get or delete)
  :No extra form;
 case(Method is put or post)
 :An extra section for the body appears;
endswitch
switch(Selected security type)
 case(Security type is custom)
  :No extra form;
 case(Security type is custom oauth2)
 :An extra section for the oauth2 parameters appears;
endswitch
if(Security type is ouath2) then(yes)
 :Users fills up the oauth2 form;
endif
repeat
if(User wants to add a header) then (yes)
 :User clicks add header button;
 :User sets a key and a value;
elseif (User wants and can remove a header) then (yes)
 :User clicks on remove in the form array;
 :Header is removed;
endif
repeat while (User wants to add or remove more headers?) is (yes) not (no)
if(Method is post or put) then(yes)
 if(User changes the body input type to Raw) then(yes)
  repeat
  :Users fills up raw input field with a JSON;
  :The JSON is validated;
repeat while (JSON is incorrect?) is (yes) not (no)
 else (no)
 repeat
  if(User wants to add a body field) then (yes)
   :User clicks add body field button;
   :User sets a key and a value;
  elseif (User wants and can remove a body field) then (yes)
   :User clicks on remove in the form array;
   :Body field is removed;
  endif
 repeat while (User wants to add or remove more body fields?) is (yes) not (no)
 endif
endif
repeat
  if(User wants to add a query url param) then (yes)
   :User clicks add query url param button;
   :User sets a key and a value;
  elseif (User wants and can remove a body field) then (yes)
   :User clicks on remove in the form array;
   :Query url param is removed;
  endif
 repeat while (User wants to add or remove more query url param?) is (yes) not (no)
if (All of the inputs are valid) then (no)
stop
endif
:User clicks on create action button;
:Calls the create action end point;
if(Returns an error) then (yes)
 :Shows error message;
else (no)
:Action table gets updated;
endif
stop
@enduml -->

![flow-diagram](https://drive.google.com/uc?export=view&id=19-nQlQ4YiG20piaUZhBrnMcbab26xDN3)

## Change history

Ticket/Issues or a some id related to the project

| Stakeholder       | Project Manager | Team         | Date       | Description            |
| :---------------- | :-------------- | :----------- | :--------- | :--------------------- |
| usil architecture | Richard Leon    | Luis Huertas | 17-03-2022 | Version 0.0.2 released |

## Redactors

| redactor     | last updated |
| :----------- | ------------ |
| Luis Huertas | 14 Mar 2022  |
