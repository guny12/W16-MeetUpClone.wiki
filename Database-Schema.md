![Image](file:///C:/Users/guny/Desktop/MeetUpClone/CookOff%20database%20Schema%20v2.PNG)

## `Users`
| column name | data type | details | default | 
| :- | :- | :- | :- |
| id | serial | not null, primary key | :- |
| firstName | varchar(50) | not null | :- |
| lastName | varchar(50) | not null | :- |
| email | varchar(75) | not null, unique | :- |
| hashedPassword | varchar | not null | :- |
| createdAt | date | not null | :- | 
| updatedAt | date | not null | :- |

## `Projects`
| column name | data type | details | default | 
| :- | :- | :- |
| name | varchar(100) | not null |
| projectOwnerId | integer | not null, foreign key references `Users` (many-to-one relationship) |
| progress | integer | not null |
| createdAt | date | not null |
| updatedAt | date | not null |

## `Tasks`
| column name | data type | details | default | 
| :- | :- | :- |
| name | varchar(100) | not null |
| startDate | date |  |
| dueDate | date |  |
| priority | integer |  |
| inProgress | boolean | not null, default: false  |
| inProgress | boolean | not null, default: false |
| projectId | integer | not null, foreign key references `Lists` (many-to-one relationship) |
| assignedStaffId | integer | not null, foreign key references `Users` (many-to-one relationship) |
| createdAt | date | not null |
| updatedAt | date | not null |

## `Notes`
| column name | data type | details| default | 
| :- | :- | :- |
| id | int | not null, primary key |
| content | text | 
| taskId | integer | not null, foreign key references `Tasks` (many-to-one relationship) |
| userId | integer | not null, foreign key references `Users` (many-to-one relationship) |
| createdAt | date | not null |
| updatedAt | date | not null |

## `TasksJoins`
| column name | data type | details |default | 
| :- | :- | :- |
| userId | integer | not null, foreign key references `Users` |
| taskId | integer | not null, foreign key references `Tasks` |
| createdAt | date | not null |
| updatedAt | date | not null |

## `ProjectsJoins`
| column name | data type | details |default | 
| :- | :- | :- |
| projectId | integer | not null, foreign key references `Projects` | 
| userId | integer | not null, foreign key references `Users` |
| createdAt | date | not null |
| updatedAt | date | not null |

## `UsersJoins`
| column name | data type | details |default | 
| :- | :- | :- |
| userId | integer | not null, foreign key references `Users` |
| contactId | integer | not null, foreign key references `Users` |
| createdAt | date | not null |
| updatedAt | date | not null |