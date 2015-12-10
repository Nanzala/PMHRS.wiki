**Permission** entity ensures that a hospital has access ONLY to its patients' records.

Permission record has the following attributes:

| **Attribute** | **Datatype** |
| -----------:| :----------|
| permission_id | uuid, PRIMARY KEY |
| record_id | uuid, FOREIGN KEY |
| hospital_id | uuid, FOREIGN KEY|
| created_at | timestamp without time zone, NOT NULL |
| updated_at | timestamp without time zone, NOT NULL |

* **permission_id** is the unique code which identifies the permissions across the entire system. This is a required field and it is a randomly generated field.
* **record_id** links the Permission table to the Patient Record table. It is a foreign key in Permission table because several permissions can be issued to different hospitals to view a patient's record. It is also a randomly generated field.
* **hospital_id** links the Permission table to the Hospital table. It is a foreign key in Permission table because a hospital can be issued with several permissions to access different patients' records. It is also a randomly generated field.
* **created_at** displays date and time a permission is created. This is a required field.
* **updated_at** displays date and time a permission is updated. This is a required field.