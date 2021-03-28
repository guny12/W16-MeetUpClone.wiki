

## `Users`
| column name | data type | details | default | 
| :- | :- | :- | :- |
| id | serial | not null, primary key | |
| username | varchar(30) | not null, unique|  |
| email | varchar(256) | not null, unique |  |
| hashedPassword | binary | not null |  |
| createdAt | timestamp | not null | now | 
| updatedAt | timestamp | not null | now |

## `Groups`
| column name | data type | details | default | 
| :- | :- | :- | :- |
| id | serial | not null, primary key |  |
| name | varchar(50) | not null, unique |  |
| description | varchar(255) | not null| |
| isPublic | boolean | not null |  false |
| createdAt | timestamp | not null | now | 
| updatedAt | timestamp | not null | now |

## `Events`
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
| createdAt | timestamp | not null | now | 
| updatedAt | timestamp | not null | now |

## `Comments`
| column name | data type | details| default | 
| :- | :- | :- | :- | 
| id | serial | not null, primary key |  |
| userId | integer | not null foreign key references `Users` (many-to-one relationship) | creator's id |
| groupId | integer | foreign key references `Groups` (many-to-one relationship) | |
| eventId | integer | foreign key references `Events` (many-to-one relationship) | |
| content | varchar(255) | not null |
| createdAt | timestamp | not null | now | 
| updatedAt | timestamp | not null | now |

## `EventAttendees`
| column name | data type | details |default | 
| :- | :- | :- | :- |
| id | serial | not null, primary key |  |
| attendeeId | integer | not null, foreign key references `Users` (many-to-many relationship)|
| eventId | integer | not null, foreign key references `Events` (many-to-many relationship)|
| createdAt | timestamp | not null | now | 
| updatedAt | timestamp | not null | now |

## `UsersGroupsJoin`
| column name | data type | details |default | 
| :- | :- | :- | :- |
| userId | integer | not null, foreign key references `Users` (many-to-many relationship)|
| groupId | integer | not null, foreign key references `Groups` (many-to-many relationship)
| createdAt | timestamp | not null | now | 
| updatedAt | timestamp | not null | now |

## `UsersJoins`
| column name | data type | details |default | 
| :- | :- | :- | :- |
| userId | integer | not null, foreign key references `Users` |
| contactId | integer | not null, foreign key references `Users` |
| createdAt | timestamp | not null | now | 
| updatedAt | timestamp | not null | now |