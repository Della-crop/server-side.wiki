# Welcome to the Della-crop server side wiki!

### Routes

| Method | path | parameters | route description |
| ------ | ---- | ---------- | ----------------- |
| POST | `\alert` | `watchSN` | To send an alert when a patient falls |
| POST | `\call` | `watchSN` | To call the nurse |
| POST | `\add` |`firstName, lastName, roomNumber, watchSN` | To add a new patient |
| UPDATE | `\update` |`firstName, lastName, roomNumber, watchSN` | To update the patient info | 
| GET | `\patients` | `firstName` or `lastName` | returns patients with the first or last name that was passed |