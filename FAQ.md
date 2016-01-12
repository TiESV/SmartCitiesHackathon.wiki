**Q1: Can "Waste mgmt company" "Create instances" of pre-defined Actors or Update data of existing Actors - or is this mostly FETCH information and all "Developers" will play with the same sample data. Example: I assume that Residents, Pedestrians, Trashbins, StreetBlocks, are all master data pre-filled in the system - and this cannot be changed/added.**

A1. All Actors will be pre-loaded with same data sets for all developers working on SmartWasteMgmt. Each developer will have their own private instances to write their waste management app, with the capability to reset (reload) the dataset at any given point of time using predefined Start/Stop Simulation TQL Queries. Developers can only Query (FETCH-Only) or WAIT on a web socket to receive updates to various Actor’s attributes. Updates to the attributes if required will be made available through predefined queries. For example: calling the query: <Atomiton.TqlInterface.InstrumentTrashBin/> may automatically update attribute: HasRF boolean attribute and start tracking volume level of the garbage.

**Q2: There is a Actor by name "Street Posts". Please can you provide details on what this Actor does. Is this same as "Street Blocks". From India perspective, is this like "Wards" under "a given Zone". For hackathon, we assume that waste mgmt company is responsbile for only one Zone and few wards (street blocks) in that Zone.**

A2: Street Posts or StreetPole are physical Poles placed at each street intersection. There are a total of 121 street posts, one at each street intersection. The purpose of the Post is to hold Odor Sensor and iBeacons (to track user’s SmartPhone device). Wards is similar to StreetBlock. For hackathon there is one management company and you (as a developer) play the role of the management company. The management company is responsible for not just one Block or ward but entire area. The entire area is : "This hackathon game is set up in the city of Sigra (Varanasi, UP) in India in a small area of 1 sq km out of town of 1535_ sq kilometers.”

**Q3: Would it be possible to get a IOT simulator that provides information if trash can is full, 50% filled or empty?**

A3: Yes, you can instrument RF sensor and get notifications on percent filled. Once the data is reset and simulation started the volumes are randomly adjusted and notified.






