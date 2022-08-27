
🧖🏻‍♀️ *Problem Statement*
    
    In United States there are 1009 fires every day and 42 residential fires every hour[1].

    Due to the limitation of current evacuation plan using EXIT sign, evacuees will have a difficult time evacuating if the buildings are complex and individuals       
    struggle to understand the building’s design.

    There were several attempts to try to fix this issue, However, they are not good enough. Wi-Fi based localization and 
    Pedestrian Dead Reckoning has its limits on the accuracy, and 2-dimensional Navigation is not good enough to make people 
    evacuate efficiently.

    Therefore, a system that can both provide high accuracy localization and efficiently way to evacuating people is needed.

    [1] U.S. Fire Administration, FEMA[2021 online]. Available: Fire Estimate Summary


📖 *Considerations*

    🥕Software : Develop an algorithm that can evacuate people efficiently.
    
    🥕Hardware : Using Beacons which consumes less energy to locate every floor.

💡 *Novelty*

    1. High accuracy of indoor localization using iBeacon
       => We researched Wi-Fi based indoor localization, and we figured out that it is not accurate enough due 
       to lack of Access Points.
       We include beacon and Access Point when we localize, and we will gain a 22% increase in accuracy.
      
    2. Real-Time socket communication and Optimized Route Algorithm
       => Most previous research works on Evacuation Algorithms based on the database. It means that they cannot modify 
       the evacuation route based on real-time data.
       Our team concentrates on real-time route modification to make sure that victims can stay away from hazards
       Our project also detects the location of the fire, so people may know the location of the fire.
      
    3. Augmented Reality
       => Since we developed an optimized route algorithm to calculate the best route, if we cannot advise victims 
       it would be useless.
       Previous work used 2D navigation and image-based navigation. for 2D navigation, It has its limits on being too 
       dependent on angles, that users cannot notice if they are on the right route.
       Image-based navigation has its limits on malfunctioning in a real situation full of smoke.
       We developed Augmented Reality for those who cannot notice exit sign. It is clear to see, and it works when 
       they do not have clear sight.

🏛 *System Overview*
 <p align="center">
   <img src="https://github.com/BeaconAR/BEST/raw/main/image/Overview.png" alt="Image Error"/>
</p>
    
    1. Raspberry Pi always tries to detect fire, and the server always checks if Raspberry Pi works or not. Once 
    Raspberry Pi detects a fire, It sends to a server an HTTP request to let the server know the situation of fire.
    
    2. Server gets blueprint of building from Database and sends the beacon status if it works well.
    
    3. Server sends a notification to the victim's mobile device, and 
    
    4. If the smartphone opens the application, it starts collecting Beacon's RSSI, UUID, major and minor value.
    
    5. Smartphone starts calculating the current location from the data collected via machine learning and sends 
    server location data
    
    6. Server calculates the fastest way to escape and sends it back to the smartphone. At this part, A* or 
    Dijkstra Algorithm will be used
    
 <p align="center">
   <img src="https://github.com/BeaconAR/BEST/raw/main/image/topology.png" alt="Image Error"/>
</p>
    
    Localize each user’s position : When raspberry pi detects fire with sensor, it send HTTP request to our server. As ther server with connected with a user’s
    smartphone with TCP connection, it makes the smartphone to receive beacon’s signal. After receiving the signal, it calculates RSSI values and localize the user’s 
    position by using triangulation.

    Optimal Evacuation Algorithm : The smartphone sends the calculated position to the server through TCP connection. The position can be synchronized in real-time 
    due to TCP connection. The server configures an optimal evacuation route with the received position and our algorithm. If any change occurs, server will find a 
    new evacuation route and notify it to the smartphone.


 
🖥️ *Environment Setting*

    ✔️Raspberry Pi 3
    
    ✔️Arduino IDE version 1.8.13
    
    ✔️Python version 3.7.3 
    
    ✔️Swift 5.5
    
    ✔️iPhone 12 with iOS 15.4
    
    ✔️Kotlin

    ✔️Android Studio

What are BEST For?
======================

BEST is Beacon-based Indoor Fire Evacuation System.  The proposed system offers the safest path based on accurate location with a user-friendly visual supplement.

When designing this system, we were adhering to the following principles:

* High Accuracy of Indoor Localization:  The RSSI values of the beacon
signals are filtered with Kalman Filter, and to calculate
the distance of the receiver and the transmitters. Machine
learning models were used for locating the user.
* Provideing Optimized Route algorithm in Real-Time : For dynamic individual fire evacuation path, q-learning Algorithm derives route considering the hazards and the components of buildings. The optimal evacuation algorithm avoids congestion by using multiple exits. Finally, the optimized route will be sent to each user in real-time.
User-friendly Navigation: The solution of a sight-blocking situation, user-friendly
* AR technology was adopted. In the 2D map the congestion
areas and the users location were viewed and the
users will be guide With a 3D Augmented Reality (AR)
navigation.