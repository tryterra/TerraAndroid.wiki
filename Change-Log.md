# TerraAndroid Versions


### 1.5.1
- Fixed an issue where GoogleFit resource was defaulted to Samsung if not GoogleFit user existed

### 1.5.0 
- Added a new aggregate type: HEALTH_CONNECT

### 1.4.23 
- Fixed a bug where you may request for aggregate with 0 data types

### 1.4.22
- Update Health Connect to 1.1.0-alpha7
- Aggregation for Speed and Nutrition_fat total has been removed due to bug on health connect API

### 1.4.21
- Fixed a bug where permissions were not correctly requested for devices under Android 14

### 1.4.20
- Fixed a bug where Health Connect permissions were not properly requested for Android 14

### 1.4.19
- Update Health Connect SDK to 1.1.0-alpha06

### 1.4.18 Send FSL logs on everypoint including failure
- Extend logging to activation and failed activations

### 1.4.17
- Added extra logging for scans on Freestylelibre sensor reading

### 1.4.16
- Fixed a bug where Freestylelibre PRO reader did may crash from activation command

### 1.4.15 
- Updated backend data models

### 1.4.14
- Compute steps from steps cadence if steps not provided

### 1.4.13
- Add check auth functionality

### 1.4.12
- Make more efficient request to health connect to avoid hitting rate limits as often

### 1.4.11
- Add timezone to all payloads

### 1.4.10
- Sort Freestylelibre on return in ascending order according to timestamp

### 1.4.9
- Correctly initialise TerraManager everytime `Terra.instance` is called 
- Added Trend data calibration for Libre 1 and Libre Pro

### 1.4.8
- Fix Google Fit normalisation to app

### 1.4.7
- Add Libre 1 calibration 

### 1.4.6
- Localise the timezone for Freestyle libre scans 

### 1.4.5
- Include Sensor State in payloads sent to Webhook for freestyle libre readings

### 1.4.4
- Updated Health Connect API and exposed functions to open, check if installed, and get granted permissions

### 1.4.3
- Introduced logging system for Freestyle libre scans for future debugging

### 1.4.2
- Introduce calibration for Pro/H Freestylelibre sensor scans

### 1.4.1
- Added payload reference to data returned when data sent to webhook

### 1.4.0
- Introduced Singleton for Terra class
- Terra class is now renamed to TerraManager
- Data is now returned to get functions as data payloads
- All data getting requests now return a (success boolean), (data DataPayload), (error TerraError?)

### 1.3.8
- Fixed a bug where initConnection crashes if Health Connect is not downloaded

### 1.3.7
- Fixed a bug for Freestyle Libre Pro/H scans where the first hour were returning erratic values instead of 0

### 1.3.6
- Fixed a bug where Freestyle Libre Pro/H scans were returning same data after 2 to 3 days

### 1.3.5
- Added support for react-native bridge where initialisation happens `onResume`

### 1.3.4
- Fixed a bug in reading FSL Pro/H where data points were repeated

### 1.3.3
- Added support for deduplication of data from scheduler
- Allow FSL reading to retry connecting to TAG multiple times

### 1.3.2 
- Added an Activity during FreestyleLibre sensor reading

### 1.3.1 
- Fixed a bug where Health Connect permissions were incorrectly called

### 1.3.0
- Added support for Health Connect

### 1.2.4
- Fixes to FSL reading from `readGlucoseData` where the reader hangs

### 1.2.3
- Fix error when no internet connection is given to the app

### 1.2.2
- Added support for Steps subscription from pedometer

### 1.2.1
- Added extra unit tests

### 1.2.0
- Custom permissions enum for Google Fit and Samsung Health
- Subscription data for Google Fit

### 1.1.5
- Added device data to Freestyle Libre scan callbacks

### 1.1.4
- Activation for Libre Pro/H fix

### 1.1.3
- Improve scheduler using Work Manager

### 1.1.2
- Error thrown when invalid dev-id being used in `initConnection`.
- Error thrown when invalid dev-id being used in initialising Terra

### 1.1.1
- Fix FSL Pro reading when calibration data not available

### 1.1.0
- Remove the need to call `initConnection` on every app open
- Improve developer experience 