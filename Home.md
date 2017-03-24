# Welcome to the Della-crop server side wiki!

### Routes

| Method | path | parameters | route description |
| ------ | ---- | ---------- | ----------------- |
| POST | `https://della-crop.herokuapp.com/alert` | `smart_watch_SN` | To send an alert when a patient falls |
| POST | `https://della-crop.herokuapp.com/call` | `smart_watch_SN` | To call the nurse |
| POST | `https://della-crop.herokuapp.com/add` |`firstName, lastName, roomNumber, smart_watch_SN` | To add a new patient |
| UPDATE | `https://della-crop.herokuapp.com/update` |`firstName, lastName, roomNumber, smart_watch_SN` | To update the patient info | 
| GET | `https://della-crop.herokuapp.com/patients` | `firstName` or `lastName` | returns patients with the first or last name that was passed |