# Table: sitesetting

| COLUMN          |TYPE (MYSQL) | CONTENT                                                     |
|-----------------|:-----------:|------------------------------------------------------------:|
| pvmsg_id        | int         | primary key                                                 |
| set_sitename    | varchar(128) | Site Name (top bar)                                        |
| set_headername  | varchar(128) | Site Name (header)                                         |
| set_emailenable | tinyint(1)   | enable site send mail (1=enable,0=disable)                 |
| set_emailmgr    | varchar(128) | email of teams/manager                                     |
| set_emailsite   | varchar(128) | email of website                                           | 
| set_stmpsrv     | varchar(128) | smtp server                                                | 
| set_stmpport    | int          | smtp port                                                  |
| set_stmpusr     | varchar(64)  | smtp username                                              | 
| set_stmppass    | varchar(255) | smtp password                                              | 
| set_announce_en | int          | for enable or disable announcement section                 |
| set_site_url    | varchar(64)  | url of site                                                | 
| set_email_smtpauth    | varchar(255) | true or false                                        | 
| set_email_authtype    | varchar(255) | LOGIN, PLAIN, ...                                    | 
| set_email_smtpsecure    | varchar(255) | tls , ssl                                          | 
| set_email_smtpautotls    | varchar(255) | true or false                                     | 

 