The **Admin** entity holds the records of the system administrators of the different hospitals in the PHMRS system.

It oversees, manages and coordinates any issues that the various hospitals experience whilst using the system.

Admin record has the following attributes:

| **Attribute** | **Datatype** |
| -----------:| :----------|
| admin_id | serial, PRIMARY KEY |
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
| created_at | timestamp without time zone, NOT NULL |
| updated_at | timestamp without time zone, NOT NULL |

* **admin_id** is the unique code which identifies the administrator of a given hospital across the entire system. This is a required field. It is unique and it is also an auto-incremented field.
* **name** is a hospital's administrator's name. It is a required field.
* **email** is the administrator's email address. It is a required field and it's default value is an empty space.
* **encrypted_password** holds the encrypted password of the administrator. It is a required field and it's default value is an empty space.
* **reset_password_token** holds token for the administrator's reset password.
* **reset_password_sent_at** displays the date and time when the reset password token was sent.
* **remember_created_at** displays the date and time an administrator's password was saved into the system.
* **sign_in_count** displays the number of times a administrator logs in. It is a required field and has a default value of zero.
* **current_sign_in_at** displays the current sign in date and time of an administrator.
* **last_sign_in_at** displays the last sign in date and time of an administrator.
* **current_sign_in_ip** displays the IP address of the administrator who is currently signed into the system.
* **last_sign_in_ip** displays the IP address of the administrator who last signed into the system.
* **confirmation_token** holds the confirmation token that is sent to a newly registered administrator.
* **confirmed_at** displays the date and time a newly registered administrator confirms their sign up email.
* **confirmation_sent_at** displays the date and time sign up registration email is confirmed by a newly registered administrator.
* **unconfirmed_email** shows the sign up emails that were not confirmed.
* **failed_attempts** shows the number of failed attempted logins of an administrator.
* **unlocked_token** shows the token of an unlocked administrator's account.
* **locked_at** displays the date and time the administrator's account is locked.
* **created_at** displays date and time an new administrator's account is created.
* **updated_at** displays date and time changes that have been made to an administrator's account.