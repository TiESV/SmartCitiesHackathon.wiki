**Q1. It is assumed that when subscribing to virtual clock, 1 tick is 1 second. Hence in one day simulation (which is one minute long), there will be 86400 ticks. With this assumption, 9:00 am = Trash dumping start = Tick number 28800 (3600 seconds in one hour, at 9:00 clock 3600*8 seconds would have elapsed). Similarly, there will be a tick number for Trash dumping end time. And similarly for lunch time and so on. The response of tick value will help us understand the time of the day and accordingly we can do some calculations. Example: We will run a smart fleet after 2:00 based on odor sensors data for that day  - so that maximum garbage is collected**.

A1. 1 tick is 500 ms (realtime) and 1 minute of virtual time. Yes, your approach to calculating time of day based on Tick Value is correct use appropriate times mentioned here. Response of Tick is explained in Virtual Clock section of document. 
Here is the sample response you will get on a web socket for each tick.
<Publish Topic="Notifications">
  <Id>VClock</Id>
  <Tick>75010</Tick>
</Publish>
 

**Q2. There is less clarity on virtual clock. What if we order fleet after 2:00 pm; and what if the software takes time; and virtual clock completes the day? How do we tie and sequence events with the virtual clock? Would this be via pause/resume simulation feature? Will it pause the virtual clock also? Can we control simulation by start/stop based on where clause, example: Start Simulation at 12:00 am in morning, Stop at 9:00 am before trash dumping starts, let software review all instrumentation, start the simulation, stop again, do something else, etc.**

A2. You can start / stop simulation and send messages to avoid client-side application lags only.


**Q3. Will we be able to send messages to residents, manage campaign when simulation is paused?**

A3. Yes, you can stop simulation and send message. But this is only to manage time-lag (see below) and not cheat the system by bombarding with 100 messages to increase the awareness!


**Q4. It is assumed that Trash bin Locations are fixed and will not change during simulation.**

A4. Correct. Trash bin locations will not change during simulation. 
 
**Q5.  How is Location defined and interpreted in the system? Is it x, y with 0,0 at one corner of square, is it in meters? or is it Latitude and Longitude? Calculating distance and sequence may depend on this data?**

A5. Locations are x,y and non-geo, the distance calculation is Manhattan I.e. |(x2-x1)| + |(y2-y1)|. Note there is no square root.
 
**Q6.   How is Slack data received in the system? Assume we have instrumented OBD, will we get only get speed and location. What will be the trigger for Slack (i.e., driver stopped more than 15 minutes)? Is there any topic to subscribe?**

A6. Yes, there is a web socket topic to subscribe and receive events. Currently there is no provision to instrument OBD
 
**Q7.  It is assumed that all master data will be set (reset) by the system - either first time or on system database reset**

A7. Yes. Reset will reset the system. Note that the SmartPhoneIds, etc are randomly assigned to various residents after each reset.
 

**Q8.  All utility function values for that resident - U(p), U(s), U(b) will be internally calculated by the Simulation software.**

A8. Yes, utility functions will be calculated for residents by Simulator. There is a query provided to check the values for each resident:
<Atomiton.TqlInterface.GetUtilityVars>
    <Id>Resident[1]</Id>
  </Atomiton.TqlInterface.GetUtilityVars>
 

**Q9.  The cost of revenue per cubic weight is not mentioned**

A9.      It is price per liter it is $0.05

**Q10.   We plan to permanently install all sensors and controllers (except ibeacon for dump site) as this is one time hardware cost; the benefits realization may not be in first x days, but assuming a larger life span, recurring benefits will outweigh the initial cost. Do we consider limit simulation run to max of 30 days for which the game will be run?**

A10. Currently the game run indefinitely. If you want 30 days for which the game will be run, you can stop the clock after 6 hours.
 
**Q11.   "It seems for awareness messages to residents, there is no relevance of the message content (in the simulation game); but it is more to do with sending the notification msg for that resident at the time of the event. For example, whether a resident is at trash bin, or at dump site, sending the msg at that time will increase the awareness value. It is assumed that the ""kudos for good work done"" content for trash bin disposal or ""you can improve and make a city better"" content for dumping on street site is of same relevance - and can be done by sending msg as follows. System will take care of increasing the awareness value in both cases. <Atomiton.TqlInterface.SendTextMessage><PhoneId>nskf64sboy-1452021443306</PhoneId></Atomiton.TqlInterface.SendTextMessage>"**


A11. Yes, that is correct. SendTextMessage only takes phoneId and ResidentId (documentation is corrected) there is no content. If message is received at right time it will improve awareness.
 

**Q12.  As time is sensitive factor when sending notification message, what if we receive the notification that resident is near the trash bin, but in case simulation speed is faster than client side program - then there will be a time gap in sending awareness msg. This could be due to many factors such as slowness of device that is running the software; queuing of notifications, and so on. How do we control time factor? Can we get a timestamp at which resident was nearby; and while posting the awareness message, we use that timestamp value to send message. This way virtual clock and resident location status are not linked. And we will always get benefit of posting the awareness msg**

A12. There is no way to rollback the virtual clock. You can stop the clock send the message and start the clock back again. The only issue is if there is a delay in sending stop clocks at right tick (which may be less likely)

**Q13.   We don't know the impact factor of running Campaign for one or more residents. How does this impact awareness of 2500 residents. Is it like if we have 1 resident, he can influence 50 residents, and how can we identify who got influenced? Will an influencer get unfluenced after x days? Please clarify on the game rules. As this is linked to cost, impact factor needs to be known to understand how much we need to use this feature**

A13. When you are running a campaign, there is a base cost ($25) each day. You have an additional cost of $2 per influencer. All the influencers they take their awareness level and multiply by 2500 and added as bonus to everyone else. For example if you find 4 residents whose awareness is 1 then entire population has awareness of 1. Every resident starts with random awareness (between 0.001 and 0.1).  Every single time you send text message it will increase their awareness by 0.01 permanaently. If you catch same resident 100 times near trash bin or disposal site, that will boost their level to 1.
 

**Q14.   Recognition program details are not mentioned. Need to know the vigilante influence factor. If one photo can influence 500 people; and 5 can influence 2500 people - then it this a one-time cost to bear? or will the utility value decrease during the program if not done?**

A14. Yes, we have de scoped vigilante behavior. This is now removed from documentation.
 
**Q15.   It seems we can reset simulation and reset database during the Hackathon period as many times. This would help us to tweak the code to get maximum value; and on the final day, you would run the same code to see the actual results. Please confirm the understanding.**

A15. Yes, you can stop/start simulation and reset database any number of times. Please refer to appropriate queries in the documentation section.

**Q16. Can the route be provided to each truck more than once a day. or is it only once a day before 10:00 am?**

A16. Route can be set any number of times, but it will only be applied at 10:00. For example, if you set / change route at after 10:00AM it will be applied the next day after 10:00AM

**Q17. Shall we assume that the uncollected garbage at Trash bins and at Dump sites will carry forward to the next day and it will not be removed/changed.** 

A17. Yes, Trash accumulates in the bin if not removed/ changed.
 
**Q18. Can we assume that truck will have intelligence that if garbage site has more waste that the remaining capacity of the truck; it will automatically fill to maximum and also reduce the Trash Volume at the Garbage Site based on the Trash collected.**

A18. If the site has more volume than what Truck can collect then the truck will collect up to its maximum capacity, then goes to waste disposal base empty at disposal site and return back to same location to pickup remaining. It can repeat multiple times if needed.

**Q19. This question maybe invalid if we can set only route per truck per day; but if not, then the question is : Would it be allowed to set only 3 or 4 stops  - and then trucks can return to some designated location.**

A19. True. Route is set only at 10:00AM. It is possible for truck to return to the landfill location even though it might not be completely full. You can do this by specifying waste management as the destination.

**Q20. We assume that it is fine to go negative (device instrumentation) on revenue balance when App starts; and it will recover based on garbage collected. Or is it necessary that we need to check how much money is in account and only then we need to instrument the devices - so that balance is never negative.**

A20. For instrumentation, if you do not have available funds then instrumentation will not be possible. You can incur negative balance if you provide cash incentives etc

**Q11: Can "Waste mgmt company" "Create instances" of pre-defined Actors or Update data of existing Actors - or is this mostly FETCH information and all "Developers" will play with the same sample data. Example: I assume that Residents, Pedestrians, Trashbins, StreetBlocks, are all master data pre-filled in the system - and this cannot be changed/added.**

A21. All Actors will be pre-loaded with same data sets for all developers working on SmartWasteMgmt. Each developer will have their own private instances to write their waste management app, with the capability to reset (reload) the dataset at any given point of time using predefined Start/Stop Simulation TQL Queries. Developers can only Query (FETCH-Only) or WAIT on a web socket to receive updates to various Actor’s attributes. Updates to the attributes if required will be made available through predefined queries. For example: calling the query: <Atomiton.TqlInterface.InstrumentTrashBin/> may automatically update attribute: HasRF boolean attribute and start tracking volume level of the garbage.

**Q22: There is a Actor by name "Street Posts". Please can you provide details on what this Actor does. Is this same as "Street Blocks". From India perspective, is this like "Wards" under "a given Zone". For hackathon, we assume that waste mgmt company is responsbile for only one Zone and few wards (street blocks) in that Zone.**

A22: Street Posts or StreetPole are physical Poles placed at each street intersection. There are a total of 121 street posts, one at each street intersection. The purpose of the Post is to hold Odor Sensor and iBeacons (to track user’s SmartPhone device). Wards is similar to StreetBlock. For hackathon there is one management company and you (as a developer) play the role of the management company. The management company is responsible for not just one Block or ward but entire area. The entire area is : "This hackathon game is set up in the city of Sigra (Varanasi, UP) in India in a small area of 1 sq km out of town of 1535_ sq kilometers.”

**Q23: Would it be possible to get a IOT simulator that provides information if trash can is full, 50% filled or empty?**

A23: Yes, you can instrument RF sensor and get notifications on percent filled. Once the data is reset and simulation started the volumes are randomly adjusted and notified.
