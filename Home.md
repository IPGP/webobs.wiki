Welcome to the WebObs wiki!

While the WebObs code is still under restricted access IPGP/SVN, this page summarizes the tofix and todo lists.


# Tofix list

* **{NODES}:** S.F. in calibration file -> arithmetic syntax does not work
* **{readfmtdata}:** fdsnws on EMSC with no data makes an error
* **{request form}:** PAPER_SIZE seems ignored
* **{request results}:** old jobs still appear in list after delete ?
* **{MC}:** cannot select date for lastevents

# Todo list

## Urgent and/or easy to do

## Less urgent and/or medium dev
* "send" button in forms -> all bold and right position
* node status -> specifies which timescale is used
* makes a grid status ?
* adds event postboard for SEFRAN3 alerts
* allows upload of user DEM

## Long term and/or heavy dev

### superproc genplot
* SUMMARY graph -> allows subplots per node (default is subplots per channel)
* MOVING_AVERAGE_SAMPLES|20,100,500 -> with shading color
* MOVING_MEDIAN_SAMPLES -> median filter

### superproc gnss
* adds an optional zoom in time series
* allows choice of referential correction (from ITRF)

### migration of old sgramtilt proc
* superproc sgram (generic spectrogram plot)
* add reading of ascii Lily files ?
