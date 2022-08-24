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

## Collecting Dataset
  TODO: how did we collect the data
### Training Dataset
### Test Dataset
## DNN Classification Model
  TODO: about the DNN
## Experiment result
  Result is not good why?
### Hypothesis 1
  TODO: issue about the packet loss & how we solved it
### Hypothesis 2
  TODO: issue about the preprocessing & how we solved it
## Experiment result
## Overview of Indoor Localization
  is it necessary?
## Indoor Localization for moving people
  about the algorithms -> with the diagram
