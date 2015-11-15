Hospital Staff entity represents the people involved in a hospital, these are doctors, nurses and so on. For now, these roles are defined in an enum set, later a new entity for roles is likely to be considered.

The hospital_staff table is as shown:

| Column Name | Attributes |
| -----------:|:-----------|
| staff_ID | string(alphanumeric), not null, unique |
| staff_first_name | string, not null |
| staff_surname | string not null |
| staff_role | string |
| DOB | date |
| email_address | string |
| phone_number | string |

- The staff_ID is the unique identifier for staff across all hospitals. This is a required field and not auto-incremented.
- The staff_name is for the first name and optional middle name of the staff member.
- The staff_surname is for the surname of the staff member.
- The staff_role is for the function of the staff member, the sample expected data (General Practitioner, Surgeon, Paediatrician, Ob/Gyn, Nurse, Midwife, Interning Doctor)
