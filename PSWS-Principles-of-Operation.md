## System Architecture
The PSWS overall architecture is modeled after the architecture of the [SATNOGS](https://satnogs.org/) (Satellite Data Collection) system. It uses a central website to which a worldwide array of small receivers uploads. Each receiver (called a "station") has an owner who has an account on the central system. Uploaded data packages are cross-referenced on a central database on the website. All data is accessible to anyone (as is the software) under an open-source model. The PSWS system is designed to have many of the same functionalities as the SATNOGS system.

<img width="640" height="360" alt="image" src="https://github.com/user-attachments/assets/e36f38f4-7de4-4ffd-96dd-cefab4a9ff0e" />

This documentation focuses on the principles of operation of the Space Weather Network (in the lower right of the diagram above), although it also discusses the uploading functions of the receiver stations (on the lower left of the diagram).

## Database Architecture
PSWS uses MariaDB, which is an open-source version of MySQL

## Overall Website Structure
The PSWS website uses the [Django framework](https://www.djangoproject.com/) for handling requests. On the PSWS system, it is [deployed](https://docs.djangoproject.com/en/5.1/howto/deployment/wsgi/modwsgi/) with [Apache](https://httpd.apache.org/) and [mod_wsgi](https://modwsgi.readthedocs.io/en/develop/).
* Apache runs as the service httpd.service
* The Watchdog (triggers processing for new uploads) runs as psws_watch7.service (the number indicates revision level)

## Web server
The web server code and files are stored under /var/www/html (standard location for Apache).

Files of particular note under this directory:

| File or Directory                        | Function                                                                   |
| ---------------------------------------- | -------------------------------------------------------------------------- |
| plotspectrum_vx.py (where x is version)  | Plots spectrum and amplitude for spectrum data                             |
| psws_addCSV.py                           | Adds an uploaded CSV file to Observations table                            |
| psws_addMAG.py                           | Adds an uploaded magnetometer file (cvs format) to Observations table      |
| psws_addOBS.py                           | Adds an uploaded spectrum file (in DRF format) to Observations table       |
| psws_watchx.py (where x is version)      | Triggered by watchdog service, handles uploaded files                      |
| stationcreationx.sh (where x is version) | Creates station including unix account and PSWS user account               |
| venv3xx (where x is the python3 version) | Virtual environment to contain python libraries for main functionality     |
| plotenv                                  | Virtual environment to contain python libraries for plotting functionality |
Under the `PSWS-Network/src/apps` directory, the Django-related directories (these map to tables or groups of tables in the database)
* accounts
	* holds users and user credentials for signing in to PSWS. Note that this is separate from the Unix user accounts used to hold uploaded data. Related to unix accounts by station name (e.g., N000001)
* analysis
	* future function are used for analyzing and displaying magnetometer data
* api
	* interface for handling heartbeats (future use may add mass downloads). Stations can send a heartbeat to the server to indicate that they are up & running (turns map icon green; note that uploads also indicate that station is running and turn icon green. Icon color is determined by the date-time the server was last contacted by the station)
* bands
	* list of frequency bands
* centerfrequencies
	* list of center frequencies
* core
	* 
* datarequests
	* 
* datatypes
	* list of data types
* instruments
	* list of instruments (created by users, each one is under a station)
* instrumenttypes
	* 
* observations
	* list of observations (each a max. of 24 hours of data) uploaded by users and cross-referenced here
* stations
	* list of stations
## Watchdog
This program/service implements a python feature ([watchdog](https://pypi.org/project/watchdog/) ) that monitors a directory or group of directories and gives your program control when a file in the monitored area changes (or appears for the first time). This is used by PSWS to provide an automated way of processing new uploads such that they can be:
- checked for presence of key metadata
- processed, typically visualization (creating a plot of the data, i.e. spectrogram or amplitude time series)
- added to the Observations table (observations_observation)

### Watchdog Processing & Logic

- Define an event_handler. This contains a list of file prefixes that the Watchdog Observer will be sensitive to and react when a file with one of the prefixes is uploaded. (Note that in the PSWS system, to notify that an upload has occurred, the station system creates a _trigger directory_ with one of these prefixes after an upload is completed. This allows lengthy uploads to occur, where the station determines when the upload is complete and informs the server in that way, thus avoiding inadvertent processing of a partial upload. The watchdog processor deletes the directory after successful processing. If processing fails, the directory is left in place for diagnostics) The **first character** of the trigger directory name indicates the **type of upload**.
- Create an observer schedule and start a separate thread.
- Monitor in a loop which repeats every 2 seconds. Comes out of loop only in case of error.
- When an UploadEvent occurs (trigger directory created), the on_created function is given control
- logic of on_created:

| Upload Type & Identifier | Type of Upload                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| continuous (c)           | Uploading station is creating Grape 1 DRF type files ([Digital RF](https://github.com/MITHaystack/digital_rf) ). Usually these are uploaded once per day, i.e., 24 hours worth of data uploaded the 00:00 UTC the following day. They can be uploaded by mirroring more frequently; these are to be processed by updating the database and re-running the plot. After parsing the trigger directory, execute the graph_command (plotspectrum_vN.py) which builds the plot(s). Plots are all stored in the static/plots directory (this is a hard requirement of Django) If graphing is successful,additional code will run the program psws_addOBS.py to add the observation to the observation to the observations_observation table. Used by Grape 1 Legacy systems and rx888 running in Grape 1 DRF compatibility mode. |
| magnetometer (m)         | Uploading station is creating [magnetometer files](https://github.com/wittend/rm3100-runMag) . These are csv files of once per second magnetometer readings, uploaded either once per day at 00:00 UTC or at shorter intervals. After parsing the trigger file, execute the program psws_addMAG.py . Plotting needs to be added, but note that the data can be in one of several formats - csv in several layouts and JSON.                                                                                                                                                                                                                                                                                                                                                                                                |
| data request (d)         | Data request (trigger directory starting with "d"): a planned mode of operation for data collection instruments is that they run using a ring buffer (overwrite the oldest data) and do not upload regularly, but just send a heartbeat; when a Science User requests data from between two date-times ("bookends"), the systems get an upload command in response to a heartbeat, and upload just the requested data. This was developed for the Grape 1 DRF system but not yet fully implemented. The heartbeat API has provision to implement this.                                                                                                                                                                                                                                                                     |
| grape 1 Legacy (g)       | _Future planned implementation_                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| grape 2 (G)              | _Future planned implementation_                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| fldigi (f)               | Uploading station is creating files which are csv formatted with metadata both in the file name and in the header area of the csv file. These are [fldigi](https://sourceforge.net/projects/fldigi/) output which can be plotted using the CWRU plotting package. _(This is a future planned implementation)_                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
### Trigger directory layout

The fields in the trigger directory are delimited by the character sequence "_#"

- Upload type - 1 character identifier, described above
- Observation #
- Instrument name or number - name was used originally, but found to be unsuitable because two users can inadvertently create same name. This is still supported, but new stations are required to use the instrument number.
- Date-Time of upload - mainly for record keeping and debugging

#### Trigger Directory Examples  
`cOBS2024-01-28T00-00_#20_#2024-01-28T20:16`
`mOBS2024-01-01T00:00_#Magnetometer2_#2024-01-28T02:59`

Note: Colons in the time above may cause compatibility problems when file is used on Windows.

### Watchdog Service Configuration
The watchdog service is configured using the standard method of creating a `.service` file within `/etc/systemd/system` similar to:

``` Service
Decription=Watchdog script

[Service]
Type=simple
User=root
Group=root
ExecStart=/usr/bin/python3 /var/www/html/psws_watchx.py
Restart=always
WorkingDirectory=/var/www/html

[Install]
WantedBy=multi-user.target
```

This file is named similarly to: `psws_watchx.service` ( where x is the version). The program mentioned in the ExecStart line (named `psws_watchx.py` where x is version) should be in the system's code area (`/var/www/html`), will run under the python interpreter located in the ExecStart line, and will be given the working directory listed in WorkingDirectory.

To start the service, do this:

``` bash
sudo systemctl daemon-reload
sudo systemctl enable psws_watchx.service
sudo systemctl start psws_watchx.service
```

See more details [here](https://medium.com/@linuxmaster/how-to-create-a-systemd-service-in-linux-using-a-python-script-96d6b889b077) .

You can restart the service using:

``` bash
sudo systemctl restart psws_watchx.service
```

Check the status of the service using:

``` bash
sudo systemctl status psws_watchx.service
```

When system is running normally, you will see something like this from the status command:

>[!todo] To Do
> Get screenshot of running service

## Data Processing
After a trigger directory is created by the uploader, the program `psws_watchx.py` runs (x being the version). It determines the type of upload and executes a follow-up program that is responsible for adding the observation to the observations table and finally producing a plot (where applicable). 

These programs are:
- `psws_addOBS.py`
	- adds a Grape 1 DRF observation to the database and calls `plotspectrum_vx.py`
- `psws_addMAG.py`
	- adds a magnetometer observation to the database
- `psws_addCSV.py`
	- adds a Grape 1 Legacy observation to the database and plots the file

Arguments sent to programs above:
- path to directory where file is to be added
- station ID (e.g., N000001; alphanumeric)
- instrument ID (from instruments table; numeric)
- trigger datetime (e.g., 2024-01-01T00:00; alphanumeric)
## User Accounts & Station Creation
For creation of Accounts and Stations in PSWS, there are two options, both semi-automated:

1. User self-service: a new user opens the PSWS web page and selects the Register Your Station button. This sends the User a confirmation email at the address the user entered; when the user responds to the validation link, Django creates a user account, adding the user to the accounts_profile table. The user then creates a Station; this calls the create_profile_and_station program, which creates a Unix user-ID and a Station (where the stations start with the letter "S" and automatically numbered sequentially). The security related part of this is the Unix account creation.
2. Administrator-created: Used manually by admin to create a Unix UserID and a Station for importing historical data. The admin uses the command below, which takes the same action as the user self-service function. The admin then needs to manually create an instrument under which to attach data for that station.

Example of usage of the manual station creation function:

```bash
python manage.py create_profile_and_station --username johndoe6 --password mypassword --email john@example.com --station_id N000014 --nickname "John's Station" --latitude 34.05 --longitude -118.25 --city "Los Angeles" --state "CA" --postal_code "90001" --antenna_1 "Test_antenna" --antenna_2 "NA" --street_address "1234 Nowhere Drive" --phone_number "123456789"
```

Note that the node designations have an alphabetic followed by 6 numbers. This differs from the CWRU design which contains an alphabetic (always "N" as of time of this writing) followed by 7 numbers. As of Jan. 2025, the plan is to allow Grape 1 Legacy and Grape 2 users to continue uploading using the 7 number node plan, and for PSWS to drop the first number (the millions place) for imports and uploads.

The create_profile_and_station code is located in `/src/apps/stations/management/commands`

## Station Uploading Layouts
There are several devices in the growing list of instrument types that can upload to PSWS. They are, in order of when they were developed:

- Grape 1 Legacy
- Grape 1 DRF
- Grape 2
- rx888
- TAPR magnetometer  
    
Except for the magnetometer, these are all based on Software Defined Receivers. Each system has a different approach to data uploading (although one of the goals of the Phase II project is to unify all data collection to a single scheme). Some detail about each of these systems can be found below; look below this page in the table of contents for information on how each of the systems uploads.
### Grape 1 Legacy
The Grape 1 Legacy system is described [here](https://hamsci.org/grape-1-fldigi-overview-specifications-sourcing) . Briefly, it is a single frequency SDR consisting of a small receiver (pluggable to select 5, 10, and 15 MHZ) and a Raspberry Pi 4 single board computer. Based on Ubuntu, it runs the program fldigi, which finds the frequency with the strongest amplitude, and creates a CSV file, recording one measurement of frequency and amplitude per second. The system daily uploads to the [WWV ARC](https://dev.azure.com/HamSCI/PSWSNetwork/_wiki/wikis/PSWSNetwork.wiki/18/Grape-1-Legacy-Uploading) web server. These uploads include metadata about the data content both in the file name and in a header within the CSV file. Contact Dave Swartz, W0DAS [mailto:swartzdaveco@gmail.com](mailto:swartzdaveco@gmail.com) for help with WWV ARC club server.

_Future plan is to modify these to upload to PSWS_

File naming convention:  
`Date-time-node#-systemtype-grid-FRQ-stationfrequency`

An example:
`2024-08-01T000000Z_N0000001_G1_EN91fh_FRQ_WWV5.csv` 

In the above:
- date-time is 2024-08-01 00:00 UTC
- node number is N0000001
- system type is G1(Grape 1)
- grid is EN91fh
- station and frequency is WWV at 5 MHz

### Grape 1 DRF
The Grape 1 DRF system is described [here](https://hamsci.org/grape-1-drf-overview-specifications-sourcing) . Based on the same small receiver board as the Grape 1 Legacy, it also uses a Raspberry Pi running Ubuntu. Briefly, the receiver board outputs a ~1 kHz signal locked to the frequency of WWV which is input into a "sound card" (actually a USB sound chip); the sound card is read by a gnuradio-based signal processing module and output as a Digital RF file.  

Each day at 00:00 UTC, the previous day's observation is closed out and uploaded. The uploader uses [lftp](https://en.wikipedia.org/wiki/Lftp) which allows you to combine a series of unix commands to be executed on the server. The actual command is:

``` bash
command = "lftp -e 'set net:limit-rate " + throttle + ";mirror --exclude tmp.* -R --verbose " + source_path + " " + obs + ";chmod 775 " + obs + ";mkdir " + triggerDir + ";chmod 775 " + triggerDir + ";exit' -u " + theStationID + "," + theToken + " sftp://" + central_host + " "
```

The composite command (to be executed on the server) is in the -e operand, and instructs the server as follows:
- Set the maximum upload speed to the configured throttle speed
- Mirror the directory located at the configured source_path location, ignoring files beginning with 'tmp'
- Set the privileges of the target directory to 775, allowing anyone to read it
- Create a trigger directory (this will be noticed by the watchdog service, which will execute a process chain to extract metadata about the upload, add the observation to the database, and create a plot when appropriate

#### Uploader Code

``` python
import os
from datetime import datetime, timezone

logfile = open("/home/ubuntu/Documents/runGrape/grape.log","a")
logfile.write("Running uploader\n")
logfile.close()

parser = configparser.ConfigParser(allow_no_value=True)
parser.read('/home/ubuntu/Documents/runGrape/uploader.config')

# settings for lftp
throttle  = parser['spectrum_settings']['throttle']

now = datetime.now(timezone.utc)
DR_pending = now.strftime('%Y-%m-%dT%H:%M')
print ("Upload starting " + DR_pending)

# get the OBS# from config file
obs = parser['spectrum_settings']['obs']

source_path = parser['spectrum_settings']['spectrum_storage'] + "/" + obs + "/"

print("Will attempt to upload observation# " + obs)

theStationID   = parser['profile']['theStationID']
theToken       = parser['profile']['token_value']  # Do not share this or post publicly
central_host   = parser['profile']['central_host']
instrumentID   = parser['spectrum_settings']['instrumentID']

    
now = datetime.now(timezone.utc)
DR_pending = now.strftime('%Y-%m-%dT%H:%M')
print(" ")
print("Upload starting, time: ",DR_pending)

triggerDir = "c" + obs + "_#" + instrumentID   + "_#" + DR_pending
    
# the below is for continuous upload; in filename we use instrumentID instead of DR_pending

command = "lftp -e 'set net:limit-rate " + throttle + ";mirror --exclude tmp.* -R --verbose " + source_path + " " + obs + ";chmod 775 " + obs + ";mkdir " + triggerDir + ";chmod 775 " + triggerDir + ";exit' -u " + theStationID + "," + theToken + " sftp://" + central_host + " " 


print("Upload command = '" + command + "'")
print("Starting upload...")
os.system(command)
```

### Grape 2
The Grape 2, described [here](https://hamsci.org/grape2) , collects WWV signals on the three frequencies of 5, 10, and 15 MHz, all at 8 kilosamples per second. At the time of this writing, collected data is uploaded to the WWV ARV web server. The data is raw data from the A/D converter.

_Future plans: the data is to be converted to DRF and uploaded to the PSWS system. This will result in larger datasets than with the Grape 1, as the Grape1 DRF system outputs data at 10 sps, whereas the Grape 2 operates as 24 ksps, 3 channels as 8 ksps each. DRF compression is able to significantly reduce dataset size._

### rx888 (WSPRDaemon)
The [rx888 SDR](https://www.rx-888.com/rx/) , also known as the WSPRDaemon as set up for PSWS is described [here](https://hamsci.org/wsprdaemon-grape-overview-specifications-sourcing). The rx888 differs from other PSWS SDRs in that it is a general purpose system capable of monitoring and digitizing the entire spectrum from (claimed) ~10 kHz to 30 MHz (Note 1), and/or a virtually unlimited number of channels within this bandwidth. Based on the modified rx888, this system uses software written by Phil Karn, KA9Q, to extract (as configured) nine channels of frequency standards (WWV on 2.5,5,10,15,20, and 25 MHz, plus CHU on 7 and 14 MHz) from the spectrum.  

For uploading, the collected spectrum data are signal processed to create a DRF database including nine subchannels all at 10 sps. Each day at 00:00 UTC the previous days' observation is closed out and the next day's observation is started; concurrently, the data is converted and uploaded to PSWS.

Modifications include:  
- Thermal conducting foam packed between the circuit board and case (to solve overheating problem)  
- Connection to external clock for GPSDO operation, usually a Leo Bodnar GPSDO unit running at 27 MHz  
- An external shelving filter  
- An external low-pass filter

### TAPR Magnetometer
Documentation to come

## Handling Data Uploads
Note: the watchdog program needs to be refactored. The following is a _planned_ processing chain. Watchdog (v8 and earlier) calls plotting and then the adder.

1. A user uploads a file (to their own home area and appropriate directory), and creates a proper trigger file (directory).
2. The watchdog (`psws_watchx.py` running as `psws_watchx.service`) notices the file and calls the appropriate "adder" program (`psws_addCSV.py`, `psws_addOBS.py`, `psws_addMAG.py`, etc.). Watchdog passes along the full path to the uploaded file, with an "event" (the event is the trigger directory name, which contains metadata of observation datetime, instrument, and timestamp of when file was uploaded)
3. The adder program checks that the instrument exists, that the instrument is of the right type and calls the appropriate plotter program (`plotspectrum_vx.py`, `plotfldigi1.py`, etc.)
4. The plotter program runs, creating a plot and storing it in `/var/www/html/PSWS/static/PSWS/plots` . If the process of creating the plot is successful, the plot program updates the database to reflect the full path to the plot file (so that it can be displayed when user looks at the observation), and deletes the trigger file. (If the trigger file remains, it tells you that the process chain didn't complete. For diagnostics, see `watchdog.log`).

The call to the plot program is as follows (where the plot program is appropriate for type of data being plotted) 

`/home/bengelke/venv/python3 plotxxxxxx.py -f /fullpath to data -e directory filename -p /var/www/html/PSWS/static/PSWS/plots/plotfilename`

Here, plotfilename is of the form NODENR_INSTRUMENTNR_DATETIME_GRID.png

e.g., N000015_180_2020-01-01T00-00_EM63ek.png

### Task Spooling
Multiple plot jobs can be submitted to a task queue using [task spooler](https://viric.name/soft/ts/) . This allows any number of plots to be started without overloading the server.
## Data Analysis and Plotting
## Download Requests
## API