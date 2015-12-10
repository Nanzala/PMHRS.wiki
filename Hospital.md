**Hospital** entity is a representation of the hospitals in the system. It holds the records of the hospitals in the system. 

A hospital record has the following attributes:

| **Attribute** | **Datatype** |
| -----------:| :----------|
| hospital_id | uuid, PRIMARY KEY |
| name | text, NOT NULL |
| location | text, NOT NULL |
| level | text, NOT NULL |
| address | text, NOT NULL |
| created_at | timestamp without time zone, NOT NULL |
| updated_at | timestamp without time zone, NOT NULL |

* **hospital_id** is the unique code which identifies the hospital across the entire system. This is a required field and because it is unique for hospital using varied systems, it is not an auto-incremented field.
* **name** is the name of the hospital. This is a required field.
* **location** represents the physical location of a hospital. It is a required field.
* **level** is a reference to the classification of the hospital, its range is from level 1 to level 5. It is a required field.
* **address** is a reference to the postal mailing address of the hospital. It is a required field.
* **created_at** displays date and time a hospital is newly registered. It is a required field.
* **updated_at** displays date and time updates that have been made to a registered hospital. It is a required field.