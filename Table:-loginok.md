# Table: loginok

| COLUMN          |TYPE (MYSQL)  | CONTENT                                                                    |
|-----------------|:------------:|---------------------------------------------------------------------------:|
| loginok_id   | int          | primary key                                                                |
| loginok_user_id   | int          | user_id                                                                |
| loginok_ip   | varchar(255) | IP address                                                                 |
| loginok_browser | varchar(255)  | full User Agent (Brower/OS)                                            |
| loginok_urlfrom | varchar(255)  | url form                                                               |
| loginok_date    | datetime      | full date of try (DEFAULT CURRENT_TIMESTAMP)                           |
