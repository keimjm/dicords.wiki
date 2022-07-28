## users
|  Column Name  | Data Type     | Details       |
| ------------- | ------------- | ------------- |
| id  | INT  | not null, primary key  |
| username  | STRING  | not null, unique, min length 3, max length 30  |
| email  | STRING  | not null, unique, min length 3, max length 255  |
| password  | STRING.BINARY  | not null  |
| imgUrl | TEXT | |
| session | TEXT | |
| createdAt  | DATE  | not null  |
| updatedAt  | DATE  | not null  |

## friends
|  Column Name  | Data Type     | Details       |
| ------------- | ------------- | ------------- |
| id  | INT  | not null, primary key  |
| relationship | TEXT | not null |
| user_id | INT | not null, foreign key |
| friend_id | INT | not null, foreign key |
| createdAt  | DATE  | not null  |
| updatedAt  | DATE  | not null  |

* `user_id` references `Users`
* `friend_id` references `Users`

## direct messages
|  Column Name  | Data Type     | Details       |
| ------------- | ------------- | ------------- |
| id  | INT  | not null, primary key  |
| user_id | INT | not null, foreign key |
| content | TEXT | not null |
| sender_id | INT | not null, foreign key |
| recipient_id | INT | not null, foreign key |
| createdAt  | DATE  | not null  |
| updatedAt  | DATE  | not null  |

* `sender_id` references `users`
* `recipient_id` references `users`


## channel message
|  Column Name  | Data Type     | Details       |
| ------------- | ------------- | ------------- |
| id  | INT  | not null, primary key  |
| user_id | INT | not null, foreign key |
| content | TEXT | not null |
| channel_id | INT | not null, foreign key |
| createdAt  | DATE  | not null  |
| updatedAt  | DATE  | not null  |

* `user_id` references `users`
* `channel_id` references `channels`


## channels
|  Column Name  | Data Type     | Details       |
| ------------- | ------------- | ------------- |
| id  | INT  | not null, primary key  |
| channel_name | INT | not null |
| server_id | INT | not null, foreign key |
| createdAt  | DATE  | not null  |
| updatedAt  | DATE  | not null  |

* `server_id` references `servers`

## servers
|  Column Name  | Data Type     | Details       |
| ------------- | ------------- | ------------- |
| id  | INT  | not null, primary key  |
| admin_id | INT | not null, foreign key |
| server_name | TEXT | not null |
| createdAt  | DATE  | not null  |

* `admin_id` references `Users`

## members
|  Column Name  | Data Type     | Details       |
| ------------- | ------------- | ------------- |
| id  | INT  | not null, primary key  |
| user_id | INT | not null, foreign key |
| server_id | INT | not null, foreign key |
| createdAt  | DATE  | not null  |
| updatedAt  | DATE  | not null  |

* `server_id` references `servers`
* `admin_id` references `users`


