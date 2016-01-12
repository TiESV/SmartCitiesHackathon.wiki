**Q1: Can "Waste mgmt company" "Create instances" of pre-defined Actors or Update data of existing Actors - or is this mostly FETCH information and all "Developers" will play with the same sample data. Example: I assume that Residents, Pedestrians, Trashbins, StreetBlocks, are all master data pre-filled in the system - and this cannot be changed/added.**

A1. All Actors will be pre-loaded with same data sets for all developers working on SmartWasteMgmt. Each developer will have their own private instances to write their waste management app, with the capability to reset (reload) the dataset at any given point of time using predefined Start/Stop Simulation TQL Queries. Developers can only Query (FETCH-Only) or WAIT on a web socket to receive updates to various Actor’s attributes. Updates to the attributes if required will be made available through predefined queries. For example: calling the query: <Atomiton.TqlInterface.InstrumentTrashBin/> may automatically update attribute: HasRF boolean attribute and start tracking volume level of the garbage.

**Q2: There is a Actor by name "Street Posts". Please can you provide details on what this Actor does. Is this same as "Street Blocks". From India perspective, is this like "Wards" under "a given Zone". For hackathon, we assume that waste mgmt company is responsbile for only one Zone and few wards (street blocks) in that Zone.**

A2: Street Posts or StreetPole are physical Poles placed at each street intersection. There are a total of 121 street posts, one at each street intersection. The purpose of the Post is to hold Odor Sensor and iBeacons (to track user’s SmartPhone device). Wards is similar to StreetBlock. For hackathon there is one management company and you (as a developer) play the role of the management company. The management company is responsible for not just one Block or ward but entire area. The entire area is : "This hackathon game is set up in the city of Sigra (Varanasi, UP) in India in a small area of 1 sq km out of town of 1535_ sq kilometers.”

**Q3: Would it be possible to get a IOT simulator that provides information if trash can is full, 50% filled or empty?**

A3: Yes, you can instrument RF sensor and get notifications on percent filled. Once the data is reset and simulation started the volumes are randomly adjusted and notified.

**Q4: What is the significance of Actor "Parking Lot Option".**

A4: ParkingLotOption is not a external facing actor, but used internally to calculated utility function which is defined as follows: "Every day, each driver has a destination and start time. The drivers will be choosing which parking lot they go for parking based on their utility functions.

Utility function: the driver assigns a utility value (U) to each parking option he/she is aware of on that day. Usually the option with the greatest U value will be chosen.”

**Q5: I assume that "Parking Lot" and "Parking Spot" Actors cannot be modified by "Parking Operators". This is master data for current hackathon event and TQL Simulator will provide the master data via the TQL FETCH APIs.**

A5: Correct, ParkingSpot and ParkingLot are pre-loaded data set and can only be queried. Updates if any will be made possible via predefined queries.

**Q6:  Can we get a simulator that provides the following**
**- For a parking lot, how many spots are currently vacant**

A6: Yes, once the simulation is started you will get notified on available parking spots.

**Q7: We were considering to build a City parking app, where User can see all parking lots near to his destination; and the operator based on his dashboard of pending Parking slots, and enabled by analytics, will give new rates every hour for his parking lot. Currently defined ParkingLotOption actor is actually giving  control to the Car owner; we wanted to have Car owner just select his destination area; so that SmartCity Parking Operator can maximize revenue of his slot by dynamic rates - and parking becomes a marketplace function for that area. This also let Car owner get benefit on which Slot is available at lowest rate; thereby minimizing both  - cost and time.**

A7: Displaying nearest parking lots based on Driver’s location can be done by simple query to ParkingLot Model which contains location; As a developer you can do the distance algorithm and show nearest lots.
The driver will be able to access all parking lot information that is available and decide where to park based on the price, distance, etc. However, this driver decision is an algorithm simulated by the program, it is not controlled by the hackathon participants; 
As a hackathon participant, you will assume the role of the parking operator, and you can decide the daily price (among other things) in order to maximize your revenue.
Although you will not be allowed to change price within the same day, you can offer a special reservation price which you make dynamic any time. 
The developer's guide, which will be published on Monday will give you more information on how to perform such controls.




