## Why Multi-Classification for Indoor Localization in specific place
  **Multi-classificiation in indoor localization provides:**
* **Consideration of specific indoor environment and building constructions** Every building has various indoor environment and building constructions. Even if two different locations are in same building, the environment and construction can be different. For example, the basement and hallway in same building.
* **Trilateration with regression model cannot be the answer.** In KSW building, RSSI from beacons that are installed at the ceilings and top of the wall didn't decrease exponentially.
* **Model would estimate the cell(The building was separated into 31 cells) that user located.** This may not estimate the exact location of user, however the accuracy would be improved and the accuracy is more important than the exact location. 

## Experiment Setting
* **Place: KSW Building**
* **Device: iPhone12, Galaxy A30**
* **22 Beacons were installed on the ceilings and at the top of the wall**
* **Devices were held by person.**
* **KSW building was divided into 31 cells**

# Experiment result
At first, experiment result was not good enough in real world test. After we collect the training and validation data, we rerun the application to collect the real test data in different date.
||Training|Validation|Test|
|-|-------|----------|----|
|accuracy|0.9152|0.8493|0.1874|
|precision|0.9270|0.8694|0.1263|
|recall|0.9031|0.8374|0.1263|
|F1score|0.9137|0.8478|0.1093|  


**We made 2 hypothesis to figure out the failure.**

## Hypothesis 1
### Beacon's transmitting frequency and the mobile's receiving frequency are different.
* **Beacon's advertising interval: 100ms**
* **iOS/Android receiving frequency: 1000ms - ⍺**


This means the packet loss between transmitters and receivers. We defined the packet loss as -200 dbm. The solution for the packet loss would be using median value of N-th beacon RSSI. Since the normal distribution for each beacon is biased, when beacon1's RSSI distribution is biased -200, this meant the beacon1 is far away from the device. On the other hand, if the beacon2's RSSI distribution is biased -60, this meant the beacon2 is near. And the packet loss would be change to the median value which is not -200.


<img width="785" alt="image" src="https://user-images.githubusercontent.com/69891604/186330574-b0276c2c-ce7e-452d-a8c0-63edf9c83efc.png">

We change the packet loss which is -200 to the median value for each columns.
<img width="785" alt="스크린샷 2022-08-24 오후 1 43 23" src="https://user-images.githubusercontent.com/69891604/186330719-23a58476-dfca-417d-8c56-0446521ff424.png">


## Hypothesis 2
  TODO: issue about the preprocessing & how we solved it
# Experiment result
## Overview of Indoor Localization
  is it necessary?
## Indoor Localization for moving people
  about the algorithms -> with the diagram
