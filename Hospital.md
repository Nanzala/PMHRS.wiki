Hospital entity is a representation of the hospitals in the system. It holds the records of the hospitals in the system. 

A hospital record has the attributes shown:

| **Column Name** | **Attributes** |
| -----------:| :----------|
| hospital_ID | string(alphanumeric), not null, unique |
| hospital_name | string, not null |
| hospital_location | string |
| hospital_level | integer |
| hospital_address | string |

- The hospital_ID is the unique code which identifies the hospital across the entire system. This is a required field and because it is unique for hospital using varied systems, it is not an auto-incremented field.
- The hospital_name is the name of the hospital. This is a required field.
- The hospital_location is where the hospital is located, the data format expected is physical address e.g. 20 Aluguntugui Street, East Legon, Accra.
- The hospital_level is a reference to the classification of the hospital, its range is from level 1 to level 5
- The hospital_address is a reference to the postal mailing address of the hospital.