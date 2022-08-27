![Generic badge](https://img.shields.io/badge/AndroidStudio-2021.2.1-green.svg) ![Generic badge](https://img.shields.io/badge/Android-31-yellow.svg) ![Generic badge](https://img.shields.io/badge/Kotlin-1.6.0-blue.svg) ![Generic badge](https://img.shields.io/badge/Firebase-android-sdk.svg)  ![Generic badge](https://img.shields.io/badge/TensorflowliteAndroid-2.3.0-orange.svg) ![Generic badge](https://img.shields.io/badge/arcore-android-sdk.svg) 

Aos AR-Evacuation Beacon is Android version of the application. AR-Evacuation With Beacons detects the beacons inside of [K-SW Square](https://m2m.tech.purdue.edu/) building in the Purdue University. The application estimates user's current indoor location and inform the optimized path to each user to flee safely from fire situation.

<p>
<img width="220" height="400" src="https://user-images.githubusercontent.com/50603005/187017771-7b551c35-262d-4e7d-8a00-f0d2ebe1f9bb.png">

<img width="220" height="400" src="https://user-images.githubusercontent.com/50603005/187017773-cd82d55a-8a19-493e-97ed-8ddec35587f8.png">

<img width="220" height="400" src="https://user-images.githubusercontent.com/50603005/187017777-0789a6a8-9a8f-4e69-b0ee-19dabbe7a572.png">

</p>


## How does it works?

### BeaconApplication
BeaconApplication is an application detects nearby beacons which are installed on the ceiling or the wall. In this project, iBeacon protocol was used, `setBeaconLayout` was set. To detect particular beacon, the UUID was set. After the UUId was set, only the beacons with specific UUID are detected. 


```kotlin
val beaconManager = BeaconManager.getInstanceForApplication(this)
BeaconManager.setDebug(true)
beaconManager.beaconParsers.clear()

// setBeaconLayout to find iBeacon
beaconManager.beaconParsers.add(BeaconParser().setBeaconLayout("m:2-3=0215,i:4-19,i:20-21,i:22-23,p:24-24"))

// set beacon period
beaconManager.backgroundScanPeriod = 1000
beaconManager.foregroundScanPeriod = 1000

// set UUID
region = Region("all-beacons", Identifier.parse("$beaconID"), null, null)
beaconManager.startMonitoring(region)
beaconManager.startRangingBeacons(region)
 
```


### LocalizationManager
LocalizationManager utilizes RSSI received from the beacons as an input of DNN model and estimates user location from model output. The DNN model is downloaded from firebase. 
The code block below is how to get model output. Since the each cell location comes out with the probability, the highest probability cell is the estimated location.

``` kotlin
private fun getModelOutput(rssiList: MutableList<Float>) {
      val labelNum = 31
      val input = ByteBuffer.allocateDirect(4 * rssiList.size).order(ByteOrder.nativeOrder())

      for (i in 0 until rssiList.size) {
         input.putFloat(rssiList[i])
      }
      // set buffer size
      val bufferSize = labelNum * java.lang.Float.SIZE / java.lang.Byte.SIZE
      val modelOutput = ByteBuffer.allocateDirect(bufferSize).order(ByteOrder.nativeOrder())
      
      // run DNN model
      interpreter?.run(input, modelOutput)
      modelOutput.rewind()
      val probabilities = modelOutput.asFloatBuffer()

      try {
         val probabilityArray = mutableListOf<Float>()

         for (i in 0 until probabilities.capacity()) {
            val probability = probabilities.get(i)
            probabilityArray.add(probability)
         }

         // highest probability is the estimated location
         val maxProbability = probabilityArray.maxOrNull()
         // map probability values ​​to labels 
         var mappedLabel: String = BeaconConstants.labelList[probabilityArray.indexOf(maxProbability)]
      } catch (e: IOException) {
         Log.e("$$$ Output Error $$$", e.toString())
      }
```




