## Chat Rooms architecture

` @TODO add textual description.`
#### Overall solution diagram
![](https://github.com/TelemedDevGroup/TelemedProtoApp/blob/master/documentation/architecture/Telemed%20ChatRoom%20solution.png)

_**Note:** to edit diagram please use [Online editing in Draw.io](https://app.diagrams.net/#HTelemedDevGroup%2FTelemedProtoApp%2Fmaster%2Fdocumentation%2Farchitecture%2FTelemed%20ChatRoom%20solution) link_


<br/><br/><br/><br/><br/><br/>


## Video conversations


` @TODO `


<br/><br/><br/>





-----

<br/><br/><br/><br/><br/><br/>

## Calendar Architecture

#### Basic requirements
* Calendar model shall support two core entity types: Appointment and AvailabilitySlot. for all types of the accounts.
* Calendar UI component shall support two representation modes:
* * basic mode (work with appointments): in this mode an user can see his calendar with grayed out areas of his non-availability and colored blocks of all associated appointments. in this mode he can only update appointments (change details, propose shift or cancel). creation of new appointment is possible via special component only.
* * mode for managing availability. ! available only for Doctors. in this mode all availability slots are represented as colored blocks at the calendar. Doctor can create new slot, edit existing by clicking on it or delete one.
* By default all patients receive one recurrent availability slot relevant to working week time, Doctors by default have no available slots and would need to create their schedule.
* Calendar model shall work with absolute time. Adaptation to user's timezone shall be done on API level, on the level of service calls.
* status and decisioning of every participant shall be tracked in the model. E.g. in case of a shifting proposal the another participant would need to accept or reject proposal.
* in the config we shall define a minimal slot for appointment increment. For the first version of app it will be 15 mins interval. appointments shall be selected in correlation to this interval, with a start time to be correlated to such a breakdown. E.g. for availability slot 10:00 10:50 and interval of 15 the start of slots can be at 10:00, 10:15 and 10:30.
* Appointment creation is a dedicated component. Available for patients only. When user selected doctor he has an action button to create an appointment. In that component he select day from data-picker and duration of an appointment, after that the component makes a call to beckend to identify list of possible slots to be used at that date (based on Availability schedule and non-booked slots of that doctor). After that the user can select one of proposals to be converted into an appointment, or check another day\options.


#### Overall solution diagram
![](https://github.com/TelemedDevGroup/TelemedProtoApp/blob/master/documentation/architecture/Telemed%20Calendar%20solution.png)

_**Note:** to edit diagram please use [Online editing in Draw.io](https://app.diagrams.net/#HTelemedDevGroup%2FTelemedProtoApp%2Fmaster%2Fdocumentation%2Farchitecture%2FTelemed%20Calendar%20solution) link_


<br/><br/><br/><br/><br/><br/>