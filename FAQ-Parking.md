**Q1: What is the significance of Actor "Parking Lot Option".**

A1: ParkingLotOption is not a external facing actor, but used internally to calculated utility function which is defined as follows: "Every day, each driver has a destination and start time. The drivers will be choosing which parking lot they go for parking based on their utility functions.

Utility function: the driver assigns a utility value (U) to each parking option he/she is aware of on that day. Usually the option with the greatest U value will be chosen.”

**Q2: I assume that "Parking Lot" and "Parking Spot" Actors cannot be modified by "Parking Operators". This is master data for current hackathon event and TQL Simulator will provide the master data via the TQL FETCH APIs.**

A2: Correct, ParkingSpot and ParkingLot are pre-loaded data set and can only be queried. Updates if any will be made possible via predefined queries.

**Q3:  Can we get a simulator that provides the following**
**- For a parking lot, how many spots are currently vacant**

A3: Yes, once the simulation is started you will get notified on available parking spots.

**Q4: We were considering to build a City parking app, where User can see all parking lots near to his destination; and the operator based on his dashboard of pending Parking slots, and enabled by analytics, will give new rates every hour for his parking lot. Currently defined ParkingLotOption actor is actually giving  control to the Car owner; we wanted to have Car owner just select his destination area; so that SmartCity Parking Operator can maximize revenue of his slot by dynamic rates - and parking becomes a marketplace function for that area. This also let Car owner get benefit on which Slot is available at lowest rate; thereby minimizing both  - cost and time.**

A4: Displaying nearest parking lots based on Driver’s location can be done by simple query to ParkingLot Model which contains location; As a developer you can do the distance algorithm and show nearest lots.
The driver will be able to access all parking lot information that is available and decide where to park based on the price, distance, etc. However, this driver decision is an algorithm simulated by the program, it is not controlled by the hackathon participants; 
As a hackathon participant, you will assume the role of the parking operator, and you can decide the daily price (among other things) in order to maximize your revenue.
Although you will not be allowed to change price within the same day, you can offer a special reservation price which you make dynamic any time. 
The developer's guide has more information on how to perform such controls.