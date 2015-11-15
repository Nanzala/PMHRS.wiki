The patient_record entity is used for the patient details that are relatively static during the course of the treatment.

The patient_record schema is shown below:

| Column Name | Attributes |
| ----------: | :----------|
| patient_record_ID | integer , not null, unique |
| patient_ID | foreign key, not null |
| hospital_ID | foreign key, not null |
| attended_by staff_ID | foreign key, not null |
| height | float, not null |
| weight | float, not null |
| temperature | float, not null |
| blood_pressure | string, not null |
| blood_group | string, not null |
| reported_symptoms | string |
| initial_diagnosis | string |
| patient_admitted | boolean |
| comments | string |
| date_arrived | datetime |
| date_discharged | datetime |

- The patient_record_ID is the unique identifier for the patient visit. This is an auto-incremented field.
- The foreign keys to the patient_records schema are 
..* patient_ID which associates to the patients schema, 
..* hospital_ID which associated to the hospital schema and 
..* the staff_ID which associates to the hospital_staff schema.

- The staff_ID represents the doctor who attended to the patient. That is, the one who gets the symptoms and makes an initial diagnosis
- The rest of the fields are the details captured when the patient checks in to a hospital.