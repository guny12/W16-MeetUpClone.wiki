### `Users`
| column name | data type | details | default | 
| :- | :- | :- | :- |
| id | serial | not null, primary key | |
| username | varchar(30) | not null, unique|  |
| firstName | varchar(30) | not null|  |
| lastName | varchar(30) | not null|  |
| email | varchar(256) | not null, unique |  |
| hashedPassword | binary | not null |  |
| createdAt | date | not null | now | 
| updatedAt | date | not null | now |
___

### `Groups`
| column name | data type | details | default | 
| :- | :- | :- | :- |
| id | serial | not null, primary key |  |
| adminId | integer | not null foreign key references `Users` (many-to-one relationship) |  |
| name | varchar(50) | not null, unique |  |
| description | varchar(255) | not null| |
| isPublic | boolean | not null |  false |
| createdAt | date | not null | now | 
| updatedAt | date | not null | now |
| imgURL | varchar(255) | | |
___
### `Events`
| column name | data type | details | default | 
| :- | :- | :- |  :- |
| id | serial | not null, primary key |  |
| name | varchar(50) | not null | |
| hostId | integer | not null foreign key references `Users` (many-to-one relationship) | creator's id |
| groupId | integer | not null foreign key references `Groups` (many-to-one relationship) | current Group's id |
| location| varchar(255) |  |
| description| text | not null |
| eventDate | date | not null |
| eventType | varchar(30) | not null |
| availableSpots | integer | not null|
| createdAt | date | not null | now | 
| updatedAt | date | not null | now |
| imgURL | varchar(255) | | |
___

### `EventComments`
| column name | data type | details| default | 
| :- | :- | :- | :- | 
| id | serial | not null, primary key |  |
| userId | integer | not null foreign key references `Users` (many-to-one relationship) | creator's id |
| eventId | integer | not null foreign key references `Events` (many-to-one relationship) | |
| content | varchar(255) | not null |
| createdAt | date | not null | now | 
| updatedAt | date | not null | now |
___

### `GroupComments`
| column name | data type | details| default | 
| :- | :- | :- | :- | 
| id | serial | not null, primary key |  |
| userId | integer | not null foreign key references `Users` (many-to-one relationship) | creator's id |
| groupId | integer | foreign key references `Groups` (many-to-one relationship) | |
| content | varchar(255) | not null |
| createdAt | date | not null | now | 
| updatedAt | date | not null | now |
___
### `EventAttendees`
| column name | data type | details |default | 
| :- | :- | :- | :- |
| id | serial | not null, primary key |  |
| attendeeId | integer | not null, foreign key references `Users` (many-to-many relationship)|
| eventId | integer | not null, foreign key references `Events` (many-to-many relationship)|
| createdAt | date | not null | now | 
| updatedAt | date | not null | now |
___
### `UsersGroupsJoin`
| column name | data type | details |default | 
| :- | :- | :- | :- |
| id | serial | not null, primary key |  |
| userId | integer | not null, foreign key references `Users` (many-to-many relationship)|
| groupId | integer | not null, foreign key references `Groups` (many-to-many relationship)
| createdAt | date | not null | now | 
| updatedAt | date | not null | now |
___
### `Followers`
| column name | data type | details |default | 
| :- | :- | :- | :- |
| id | serial | not null, primary key |  |
| userId | integer | not null, foreign key references `Users` |
| followerId | integer | not null, foreign key references `Users` |
| createdAt | date | not null | now | 
| updatedAt | date | not null | now |