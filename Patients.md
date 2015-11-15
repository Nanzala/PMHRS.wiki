Patients entity is used for keeping the identity information of a patient.

The entity fields are:

| Column Name | Attributes |
| ----------: | :--------- |
| patient_ID |  string(alphanumeric), not null, unique |
| patient_first_name | string, not null |
| patient_surname | string not null |
| gender | enum, not null |
| DOB |  date, not null |
| phone_number | string, not null |
| email_address | string |
| next_of_kin | string |

- The patient_ID is the unique identifier associated with a patient, this is a required field and it is not auto-incremented.
- The first_name field is used for the first name and optional middle name for the patient.
- The gender field is an enum set of either male or female 
