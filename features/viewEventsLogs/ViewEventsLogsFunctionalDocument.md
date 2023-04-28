# View events logs: Functional document

| app          | feature id  | feature type | feature name     |
| :----------- | ----------- | :----------- | :--------------- |
| eventhos-web | feature_032 | web          | view events logs |

An admin edits an event

## Authentication

-####LINK/REPLACE####-

## Full functional video

:video_camera: [full video](https://drive.google.com/file/d/1iZ6zFDnAdNJ5xKk4vWie0WvYwruojGei/view)

### Authorization

Video timestamp: [0:08](https://drive.google.com/file/d/1iZ6zFDnAdNJ5xKk4vWie0WvYwruojGei/view?t=8s)

| Role  | Option | Type |
| :---- | :----- | :--- |
| admin | `*`    | web  |

### User UI Flow

Video timestamp: [0:25](https://drive.google.com/file/d/1iZ6zFDnAdNJ5xKk4vWie0WvYwruojGei/view?t=25s)

| Step | Local                                                                                                                                          |
| ---- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| 01   | `http://localhost:4200/dashboard/events-logs/logs-list`                                                                                        |
| 02   | `http://localhost:4200/dashboard/events-logs/logs-list/event-contracts?receivedEventId=<receivedEventId>`                                      |
| 03   | `http://localhost:4200/dashboard/events-logs/logs-list/event-contracts/contract-details?receivedEventId=<receivedEventId>&detailId=<detailId>` |

### Flow chart

Video timestamp: [1:50](https://drive.google.com/file/d/1iZ6zFDnAdNJ5xKk4vWie0WvYwruojGei/view?t=1m50s)

<!-- @startuml
start
:User want to view the events logs;
:User goes to the events logs page;
if(User want to filter the events logs table) then (yes)
 repeat :User uses the filters inputs;
 :Table gets filtered;
 repeat while(Users want to modify the filters) is (yes) not (no);
endif
if (User wants to access the received event details) then (yes)
 :User clicks the button of the last column of the received events table in one of the rows;
 :Platform goes to received event details and executed contracts list;
 if(User wants to get one of the executed contracts details)
  :User clicks the button of the last column of the contracts table in one of the rows;
  :Platform goes to the contract execution details page;
 endif
endif
stop
@enduml  -->

![flow-diagram](https://drive.google.com/uc?export=view&id=1dGqGa2A6beMZKgVL61hMsQ57yBoPGbQw)


### **Direct Dependencies**

<!-- 
@startmindmap
* Events log
** list all systems
*** /system
**** data base mysql
** list by system name
*** /event/received
**** data base mysql
** list by range of dates
*** /event/received
**** data base mysql
** list all events log
*** /event/received
**** data base mysql
** list by paginate
*** /event/received
**** data base mysql
@endmindmap
-->

![image](https://user-images.githubusercontent.com/66818290/235237757-1a943bc0-d165-483a-a0ab-f8c18fcabeda.png)



| App Id     | Api Endpoint code | Api Endpoint url
| :----------- | ------------ | :----------- |
| Events log - list all systems | 4ae998ad8b9d | /system |
| Events log - list by system name | [b8ab486c3326](https://github.com/usil/eventhos-api/wiki/GetReceivedEventsTechnical#gets-the-received-events---technical) | /event/received |
| Events log - list by range of dates | [b8ab486c3326](https://github.com/usil/eventhos-api/wiki/GetReceivedEventsTechnical#gets-the-received-events---technical)  | /event/received |
| Events log - list all | [b8ab486c3326](https://github.com/usil/eventhos-api/wiki/GetReceivedEventsTechnical#gets-the-received-events---technical)  | /event/received |
| Events log - list by paginate | [b8ab486c3326](https://github.com/usil/eventhos-api/wiki/GetReceivedEventsTechnical#gets-the-received-events---technical)  | /event/received |



## Change history

Ticket/Issues or a some id related to the project

| Stakeholder       | Project Manager | Team         | Date       | Description            |
| :---------------- | :-------------- | :----------- | :--------- | :--------------------- |
| usil architecture | Richard Leon    | Luis Huertas | 17-03-2022 | Version 0.0.2 released |

## Redactors

| redactor     | last updated |
| :----------- | ------------ |
| Luis Huertas | 14 Mar 2022  |
| Diego Ramos | 26 Mar 2023  |
