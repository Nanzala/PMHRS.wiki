The 'Admin' entity holds the records of the system administrators of the different hospitals in the PHMRS system.

It oversees, manages and coordinates any issues that the various hospitals experience whilst using the system.

A admin record has the attributes shown:

| **Column Name** | **Attributes** |
| -----------:| :----------|
| id | serial, PRIMARY KEY |
| name | text, NOT NULL |
| email | text, NOT NULL, DEFAULT '' |
| encrypted_password | text, NOT NULL, DEFAULT '' |
| reset_password_token | text |
| reset_password_sent_at | timestamp without time zone |
| remember_created_at | timestamp without time zone |
| sign_in_count | integer, NOT NULL, DEFAULT 0 |
| current_sign_in_at | timestamp without time zone |
| last_sign_in_at | timestamp without time zone |
| current_sign_in_ip | inet |
| last_sign_in_ip | inet |
| confirmation_token | text |
| confirmed_at | timestamp without time zone |
| confirmation_sent_at | timestamp without time zone |
| unconfirmed_email | text |
| failed_attempts | integer, NOT NULL, DEFAULT 0 |
| unlock_token | text |
| locked_at | timestamp without time zone |
created_at | timestamp without time zone, NOT NULL |
updated_at | timestamp without time zone, NOT NULL |