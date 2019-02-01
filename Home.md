Welcome to the WebObs wiki!

This page summarizes the tofix and todo lists.

For WebObs users and administrators, main documentation can be found in the [user's manual PDF](https://github.com/IPGP/webobs/blob/master/DOC/user-manual/WebObs_Manual.pdf).


# Tofix list

* **{NODES}:** S.F. in calibration file -> arithmetic syntax does not work
* **{readfmtdata}:** fdsnws on EMSC with no data makes an error
* **{request form}:** PAPER_SIZE seems ignored
* **{request results}:** old jobs still appear in list after delete ?
* **{MC}:** cannot select date for lastevents
* **{MC}:** selection of only one day doesn't work and selects the full week

# Todo list

## Urgent and/or easy to do
* add a parameter to MC3.conf to select the MSEEDREQ_CGI 'all' parameter (currently hard coded in mc3.pl)

## Less urgent and/or medium dev
* "send" button in forms -> all bold and right position
* node status -> specifies which timescale is used
* makes a grid status ?
* adds event postboard for SEFRAN3 alerts
* allows upload of user DEM
* mseedreq.pl ask for a seedlink to arclink delay in full number of hours, needs to either support decimal numbers or to round to the nearest integer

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
