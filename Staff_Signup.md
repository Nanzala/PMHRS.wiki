**Staff_Signup** entity is a representation of the hospital staff in the system. It holds the records of the staff of each hospital in the system. 

A staff_signup record has the following attributes:

| **Attribute** | **Datatype** |
| -----------:| :----------|
| staff_signup_id | serial, PRIMARY KEY |
| email | text |
| token | text |
| created_at | timestamp without time zone |
| updated_at | timestamp without time zone |
| valid_until | date |
| activated | boolean |

* **staff_signup_id** is a unique code which identifies each staff signed up in a hospital. It is issued to members of staff so as to prevent unauthorised people from signing up into a hospital's system.
* **email** represents the email address of a staff member.
* **token** is the token emailed to the staff member containing their username and default password to the system.
* **created_at** displays date and time a new staff member's signup is created.
* **updated_at** displays date and time changes have been made to a staff member's signup.
* **valid_until** displays the final date the staff signup token is valid.
* **activated** shows whether the staff member's account has been activated.