# Edit action: Functional document

| app          | feature id  | feature type | feature name     |
| :----------- | ----------- | :----------- | :--------------- |
| eventhos-web | feature_027 | web          | edit action form |

An admin can delete an event.

## Authentication

-####LINK/REPLACE####-

## Full functional video

:video_camera: [full video](https://drive.google.com/file/d/1rp8Onu1fO708OVVFIR5RcgjXadpHTj8Q/view)

### Authorization

Video timestamp: [0:08](https://drive.google.com/file/d/1rp8Onu1fO708OVVFIR5RcgjXadpHTj8Q/view?t=8s)

| Role  | Option | Type |
| :---- | :----- | :--- |
| admin | `*`    | web  |

### User UI Flow

Video timestamp: [0:25](https://drive.google.com/file/d/1rp8Onu1fO708OVVFIR5RcgjXadpHTj8Q/view?t=25s)

| Step | Local                                                             |
| ---- | ----------------------------------------------------------------- |
| 01   | `http://localhost:4200/dashboard/action`                          |
| 02   | `http://localhost:4200/dashboard/action/edit?actionId=<actionId>` |

### Flow chart

Video timestamp: [0:50](https://drive.google.com/file/d/1rp8Onu1fO708OVVFIR5RcgjXadpHTj8Q/view?t=50s)

<!--@startuml
!theme vibrant
start
 :User wants to edit one action;
 :User goes to the action page in eventhos platform;
 :In the actions table list the user clicks on edit button in one of the rows;
 :Platform goes to the edit action page with the original action values filled in;
repeat
 if(User wants to modify the action basic information) then (yes)
 :User modifies the basic action information form values;
 endif
 if(User wants to modify the http configuration form)
:User modifies the http configuration form values;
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
 :Users fills in or modifies the oauth2 form values;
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
endif
backward: Show error message;
repeat while (All of the inputs are valid) is (no) not (yes)
:User clicks on update action button;
:Calls the update action end point;
if(Returns an error) then (yes)
 :Shows error message;
else (no)
:Action table gets updated;
:Platform goes to the actions page with the updated actions table;
endif
stop
@enduml -->

![flow-diagram](https://drive.google.com/uc?export=view&id=16J5OjqQ3RwXOW9CrmVMXO4NaQ-UAjhEz)

## Change history

Ticket/Issues or a some id related to the project

| Stakeholder       | Project Manager | Team         | Date       | Description            |
| :---------------- | :-------------- | :----------- | :--------- | :--------------------- |
| usil architecture | Richard Leon    | Luis Huertas | 17-03-2022 | Version 0.0.2 released |

## Redactors

| redactor     | last updated |
| :----------- | ------------ |
| Luis Huertas | 14 Mar 2020  |
