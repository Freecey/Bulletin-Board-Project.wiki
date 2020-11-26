# Table: pvmsg

| COLUMN          |TYPE (MYSQL) | CONTENT                                                     |
|-----------------|:-----------:|------------------------------------------------------------:|
| pvmsg_id        | int         | primary key                                                 |
| pvmsg_subject   | varchar(64) | message subject                                             |
| pvmsg_content   | text        | message content                                             |
| pvmsg_from      | int         | author/sender of the message (user ID)                      |
| pvmsg_to        | int         | receiver of the message (user ID)                           |
| pvmsg_read      | int         | 0=unread, 1=read                                            | 
 