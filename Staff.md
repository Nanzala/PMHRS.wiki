**Staff** entity represents the staff members in a hospital; doctors, nurses, lab technicians and so on. 

Staff record has the following entities:

| **Attribute** | **Datatype** |
| -----------:|:-----------|
| staff_id | uuid, PRIMARY KEY |
| name | text, NOT NULL |
| role | text, NOT NULL |
| address | text |
| phone | text |
| created_at | timestamp without time zone, NOT NULL |
| updated_at | timestamp without time zone, NOT NULL |
| encrypted_ssn | text, NOT NULL |
| email | text, NOT NULL, DEFAULT ''|
| encrypted_password | text, NOT NULL, DEFAULT '' |
| reset_password_token | text |
| reset_password_sent_at | timestamp without time zone |
| remember_created_at | timestamp without time zone |
| sign_in_count | integer, NOT NULL, DEFAULT 0 |
| current_sign_in_at | timestamp without time zone |
| last_sign_in_at | timestamp without time zone |
| current_sign_in_ip | inet |
| last_sign_in_ip | inet |
| failed_attempts | integer, NOT NULL, DEFAULT 0 |
| unlock_token | text |
| locked_at | timestamp without time zone |

* **staff_id** is the unique identifier for staff across all hospitals. This is a required field and not auto-incremented.
* **name** shows the name of the member of staff.
* **role** is for the function of the staff member, the sample expected data (General Practitioner, Surgeon, Paediatrician, Ob/Gyn, Nurse, Midwife, Interning Doctor, etc)
* **address** is the physical address of a hospital's staff member.
* **phone** is the phone number of a hospital's staff member.
* **created_at** displays the date and time the staff member's account is created. This is a required field.
* **updated_at** displays the date and time the staff member's account is updated. This is a required field.
* **encrypted_ssn** holds the encrypted social security number of a hospital staff member. This is a required field.
* **email** is a hospital staff member's email address. it is a required field and it's default value is an empty string.
* **encrypted_password** holds the encrypted password of the hospital staff member. it is a required field and it has a default value of an empty space.
* **reset_password_token** holds the token for the hospital staff member's reset password.
* **reset_password_sent_at** displays the date and time when the reset password token was sent.
* **remember_created_at** displays the date and time a hospital staff member's password was saved into the system.
* **sign_in_count** displays the number of times a hospital staff member logs in. It is a required field and has a default value of zero.
* **current_sign_in_at** displays the current sign in date and time of a hospital staff member.
* **last_sign_in_at** displays the last sign in date and time of a hospital staff member.
* **current_sign_in_ip** displays the IP address of the hospital staff member who is currently signed into the system.
* **last_sign_in_ip** displays the IP address of the hospital staff member who last signed into the system.
* **failed_attempts** shows the number of failed attempted logins of a hospital staff member.
* **unlock_token** shows the token of an unlocked hospital staff member's account.
* **locked_at** displays the date and time the hospital staff member's account is locked.