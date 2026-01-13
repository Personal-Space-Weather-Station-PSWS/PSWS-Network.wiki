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

>[!note] Trigger Directory Examples  
`cOBS2024-01-28T00-00_#20_#2024-01-28T20:16` 
`mOBS2024-01-01T00:00_#Magnetometer2_#2024-01-28T02:59`

>[!warning] Warning
Colons in the time above may cause compatibility problems when file is used on Windows.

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
## User Accounts
## Handling Data Uploads
## Data Analysis and Plotting
## Download Requests
## API