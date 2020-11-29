# Table: logattempts
| COLUMN          |TYPE (MYSQL)  | CONTENT                                                                    |
|-----------------|:------------:|---------------------------------------------------------------------------:|
| logattempt_id   | int          | primary key                                                                |
| logattempt_ip   | varchar(255) | IP address                                                                 |
| logattempt_browser | varchar(255)  | full User Agent (Brower/OS)                                            |
| logattempt_urlfrom | varchar(255)  | url form                                                               |
| logattempt_date    | datetime      | full date of try (DEFAULT CURRENT_TIMESTAMP)                           |
| logattempt_email   | varchar(128)  | email input                                                            |
| logattempt_pwd     | varchar(255)  | wrong password input                                                   |