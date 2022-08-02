# Create contract: Functional document

| app          | feature id  | feature type | feature name         |
| :----------- | ----------- | :----------- | :------------------- |
| eventhos-web | feature_029 | web          | create contract form |

An admin creates a contract.

## Authentication

-####LINK/REPLACE####-

## Full functional video

:video_camera: [full video](https://drive.google.com/file/d/1t80VTAoj4iRgNPvVGX15drcEgR6qF7iR/view)

### Authorization

Video timestamp: [0:08](https://drive.google.com/file/d/1t80VTAoj4iRgNPvVGX15drcEgR6qF7iR/view?t=8s)

| Role  | Option | Type |
| :---- | :----- | :--- |
| admin | `*`    | web  |

### User UI Flow

Video timestamp: [0:30](https://drive.google.com/file/d/1t80VTAoj4iRgNPvVGX15drcEgR6qF7iR/view?t=30s)

| Local                                      |
| ------------------------------------------ |
| `http://localhost:4200/dashboard/contract` |

### Flow chart

Video timestamp: [0:42](https://drive.google.com/file/d/1t80VTAoj4iRgNPvVGX15drcEgR6qF7iR/view?t=42s)

![flow-diagram](https://drive.google.com/uc?export=view&id=1_NwlZ7_xuft9xzhtEEKf1nK-NHNVKw7P)

### Order feature

- by default order is zero
- orders with same value are executed in parallel
- orders with sequential values, are executed sequentially 
- a mix of previous values, works!

## Change history

Ticket/Issues or a some id related to the project

| Stakeholder       | Project Manager | Team         | Date       | Description            |
| :---------------- | :-------------- | :----------- | :--------- | :--------------------- |
| usil architecture | Richard Leon    | Luis Huertas | 17-03-2022 | Version 0.0.2 released |

## Redactors

| redactor     | last updated |
| :----------- | ------------ |
| Luis Huertas | 14 Mar 2022  |
