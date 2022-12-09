# TerraAndroid Versions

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