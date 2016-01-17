    
* Please make sure you select one of the 3 solutions

* If you have selected “Unsure” at the time of registration, please select one of the 3 solutions. Sign in to your account from http://tiesv.atomiton.com and browse through the models. You should have received the credentials;

* Use the documentation link https://github.com/TiESV/SmartCitiesHackathon if you want to check into the 3 problem areas before choosing one.

* We advise you against working on more than one solution. Each of them is fairly complex and a focused effort is needed to make your development successful.

* Remember to initialize your data

* If you decided to work on the Water Access or Waste Management problems, you need to initialize your data, because you will be working on a designated simulation instance of your own. Please read the respective documentations for these two solutions to find the Macros for data initialization. https://github.com/TiESV/SmartCitiesHackathon

* If you do not initialize your data, the queries will return NoResult

* Take advantage of the documentation

* The documentations not only contain descriptions of technical functions, but can also help you understand the design of the problem space so that you can better tackle it.
 
* Please send your questions to tie-sc-support@googlegroups.com. We will respond in a timely matter.

***
**Jan 13th**

Using queries

Before you run the waste management or water management queries, make sure to initialize the database. Otherwise the queries will return NoResult. If you are working on Parking, you don’t need to initialize the database because is has been done for you.
Execute ResetDatabaseAndStartTheSimulation or ResetDatabaseWithoutStartingTheSimulation queries to initialize the database
Make sure to run queries over HTTP Endpoint and not Websocket

The artificial clock

Each game runs on a accelerated time line according to an artificial clock

In waste management, 1 tick is 500 ms of real time and 1 minute of virtual time
In water management, 1 tick is 2000 ms (2s) of real time and 1 minute of virtual time
In parking, 1 tick is 2000 ms (2s) of real time and 1 minute of virtual time
You can subscribe to and listen to the clock ticks. Please look into the documentations for instructions of “Subscribe to or query the artificial clock time".


Start and stop simulation

If you are running waste management or water management, you can reset simulation and reset database as many times as you want. This will help you improve your program as you try it out repeatedly.
If you are running parking, you cannot stop or reset the simulation yourself because other developers are sharing the instance with you. We will reset the simulation for you on demand. Just send email to support requesting reset of simulation.

***
**Jan 14th**

Do I need to create an UI application?
The simple answer is “yes”. An UI app is not required but strongly recommended.
You can certainly meet your business and functional goals without a UI. But an application UI helps you present and articulate your story to the rest of the world. It will contribute to your usability and originality performance.
 
What applications should I create?

There is no set recipe. We encourage you to think from the perspective of the roles. Here are some ideas:

In Waste management:
Residents: can they have mobile apps that provide awareness or education?
Workers: Can they access routing instructions or pick up locations on the map?
Operator: should the waste management company have a central dashboard or management console? 

In Water management:
Residents: can they benefit from a mobile app that shares information with them?
NGO: Does the NGO need a management app?
 
In Parking:
Driver: what information or tools do drivers need when they are looking for parking?
Operator: what information or tools will help operator manage his/her daily business?       

Every team is different and has different strengths. Optimally allocate your time for the best results, but also remember to have the most fun out of it!    

***
**Jan 15th**

Why can’t I query and get the street dumping sites?

Unless you have installed odor sensors on the street poles near the dumping sites, they will not be available in your queries.  Not all street poles have street dumping sites next to them, so start by installing some sensors on the poles and plan economically.

The query to install odor sensor is located in #11 in the waste management doc on GitHub:

<Atomiton.TqlInterface.InstrumentStreetPole>

    <PoleId>Pole[80]</PoleId>

    <SensorType>Odor</SensorType>

</Atomiton.TqlInterface.InstrumentStreetPole>

 
How do I know if a well is contaminated?

Yes, we do maintain the contamination status of the well water, however it is not directly accessible to you unless you buy and install an E. Coli sensor in the well. The E. Coli sensor will give you the bacteria concentration reading from the well. 

The macro to get E. Coli sensor is located in #29 in the water management doc on GitHub:

<buyWellEColiSensor>

    <WellId>Well -1</ WellId>

</buyWellEColiSensor>

 

How do I know my parking lot vacancy?

There are infrared sensors in your parking lots. However, your parking lots will not count for you their vacancy numbers. You can keep a count of your vacancy rate by subscribing to the parking spot.

The ParkingSpot Subscription is located in #6 in the parking doc on GitHub:

<Query Storage='TqlSubscription'>

    <Save>

        <TqlSubscription Label=”CityParkingApp” sid='20'>

            <Topic>parkingmanagement.management.ParkingSpot.*</Topic>

        </TqlSubscription>

    </Save>

</Query>

 
In real IoT applications, you would use sensors and events to extend your ears and eyes (and noses as well), and bring the world into your desktop just like in this Hackathon.

