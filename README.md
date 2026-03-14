# DatabasePractice
## UserType
| Type | description |
|---|---|
| customer | customer of the system |
| admin | manager of the system |

## User
| Arrtibute | Data Type | Description | Constraints |
|---|---|---|---|
| user_id | serial | unique identifier of user | Primary Key |
| firstname | varchar(255) | user's firstname | not null |
| surname | varchar(255) | user's surname | not null |
| phonenumber | varchar(10) | user's phonenumber | not null |
| user_type | UserType | role of the user | default: customer |

## Appointment
| Arrtibute | Data Type | Description | Constraints |
|---|---|---|---|
| appointment_id | serial | unique indentifer of appointment | Primary Key |
| broken_part | varchar(255) | the part of the car that is broken | None |
| short_description | varchar(255) | brief description of the appointment | None |
| user_id | integer | user id of the user that created this appointment | Foreign Key, not null |
| car_id | integer | car id of the car that needs fixing | Foreign Key, not null |

## Car
| Arrtibute | Data Type | Description | Constraints |
|---|---|---|---|
| car_id | serial | unique ofcar | Primary Key |
| brand | varchar(255) | brand of the car | not null |
| model | varchar(255) | model of the car | not null |
| owner | integer | owner of the car | not null |
