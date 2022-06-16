There are currently two main components of gateway software which are set for deployment and can be found at [shared drive as zip folder](https://packagingautomationltd-my.sharepoint.com/:u:/g/personal/muhammad_usman_pal_co_uk/EabO6xa9hl1Ikxbj3PDfCPgBJY0olHWD9pSOPoZiXvkLIw?e=fUfdF9):
1. Data Transfer Layer (Logstash folder + Java installer)
2. Data Sync Layer (Batch File + AWS CLI Installer + .aws folder)

## Data Transfer Layer
Data transfer layer setup consists of three key steps:
1. Installing Java in the machine
3. Preparing the Configuration file
4. Running Logstash as a service

### Installing Java in the machine
Java installer is provided in the shared zip folder and can be found on the path [Gateway_Software\Data_Transfer_Layer](https://packagingautomationltd-my.sharepoint.com/:f:/g/personal/muhammad_usman_pal_co_uk/Ev7YFG-_tTlEjNlu3pPGPaYB1JALj668A0pyd_7ibtC8fQ?e=jN8B44) with the name JavaSetup8u281.exe. Running this installer will setup Java in the machine.

### Preparing the Configuration file for release
The configuration file syncs the data transfer layer with our requirements of the data. This configuration file can be found at the path Gateway_Software\Data_Transfer_Layer\logstash\logstash-release-mw.conf 
The provided configuration file is already setup for the first client release. Setting up configuration file at this point of time only involves one step in which one change needs to be made at line 16:
```
  mutate {
      add_field => { "[@metadata][mw_index]" => "dev-mw-pal123" }
  }
```

`pal123` at the end of line needs to be changed with the client ID (this is already replaced with **client1** which is ID of our first client) and the same ID would be used in S3 bucket created for that client which was generated while creating the client in dashboard. [This Trello card](https://trello.com/c/35NjULqa/71-config-file-finalizing) contains the details about configuration file preparation for deployment. 

Note: The current version of configuration file ([commit](https://github.com/musman2012/PAL_DC_Web/commit/bab73f77ac9e85a21a21816d8a668f54c044e32f)) is fully synced with the format provided in Wiki page and with the data sample we have
[QuickTestSample.log](https://github.com/musman2012/PAL_DC_Web/files/8806974/QuickTestSample.log). [This version](https://raw.githubusercontent.com/musman2012/PAL_DC_Web/bab73f77ac9e85a21a21816d8a668f54c044e32f/Logstash_conf_datasets/logstash-release-mw.conf) of configuration file is tested against the data mentioned earlier. One way to start preparing config file for client could be to download this configuration file and try testing it on the minimal data on the client's device before ingesting the real data.

### Running Logstash as a Service
We need to have NSSM to enable the Logstash run as a service. Once we have NSSM (added to package), copy nssm.exe to bin folder in Logstash and run the following command.

```
 .\bin\nssm.exe install logstash
```

![image](https://user-images.githubusercontent.com/13793790/172181064-d97caffa-f807-45c3-a9f2-3fec2f83752d.png) 


<img src="https://user-images.githubusercontent.com/13793790/172180864-e1853d67-8cc3-4483-9dde-30f05452a655.png" width="450" height="160">

> Item to do: How the client id is generated and at what other places it is being used.

### How to create a new client in Dashboard
Steps written here

### Creating the S3 bucket
Every client will have its own bucket which will be used for saving the recipe configurations for that client. These configurations will be synced with the client's device's folder using a script running within the device. The name of this bucket will be used (and will be updated for every client) in the script for calling the right bucket. For the release, we will only have one client (client1) and its bucket name is (mw-pal-client1) which is already created.

## Data Sync Layer
Data sync layer is responsible for getting the updated configuration files (only recipe list initially) from the server (S3 bucket) and saving it to a dedicated folder in the gateway device. 

### Data Sync Layer Setup
Setting up the data sync layer will require following four steps to take:
1. Installing AWS CLI in gateway device
2. Setting AWS Credentials
3. Configuring Batch File
4. Running Batch File in the scheduler

#### Installing AWS CLI in gateway device
AWS CLI installation file will be in the installation package (Gateway_Software/Data_Sync_Layer) named as ‘AWSCLI64PY3.msi’ which should be used to install the AWS CLI. [This installer](https://packagingautomationltd-my.sharepoint.com/:u:/g/personal/muhammad_usman_pal_co_uk/Ef8GjsSPhzdKky0IUi-o9IoBYfatb1BWiGrctXfFMZSK3A?e=xHacxW) can also be found at Package Automation OneDrive folder.
To test the installation, use aws --version command.
If you are unable to find the program, you might have to [add AWS CLI to your path](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-path.html).

#### Set AWS Credentials
There is a .aws (Gateway_Software/Data_Sync_Layer/.aws) folder provided with the package and can also be found in [shared drive folder](https://packagingautomationltd-my.sharepoint.com/:f:/g/personal/muhammad_usman_pal_co_uk/EkJziqkkOJlMqmEO-k0Fq5ABynSt98yPjQecZxttWjJAKA?e=vdOa7S). Save it to the user folder which you want to use for running this component (IoT user is being used in our case).
Alternatively, use the command line (aws configure) to set the following credentials:
```
aws_access_key_id = AKIA57TKTI7LNIYHCW4Q
aws_secret_access_key = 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
region = eu-west-2
```
### Configuring Batch File

Batch file is also added to the Sync Layer folder in the gateway software package provided (Gateway_Software/Data_Sync_Layer) and named as S3Backup.bat. This can also be found in [One drive shared folder](https://packagingautomationltd-my.sharepoint.com/:f:/g/personal/muhammad_usman_pal_co_uk/EkJziqkkOJlMqmEO-k0Fq5ABynSt98yPjQecZxttWjJAKA?e=vdOa7S). Following steps will be done on batch file for setting it up for the particular client.
1. Right click on S3Backup.bat and click on Edit. Once the file is opened, update line 2 <ADD CLIENT ID HERE> with the client id. 
Note: For the MVP, we only have two sites to cater, i.e. PA and one of their clients. Therefore fixed config files will be given with their bucket name already added (mw_pal_pal & mw_pal_client1)
2. (Optional step) If you want to configure where the synced files should be saved in gateway device, update line 3 variable value with the desired path.
3. (Testing step) Double click on the batch file to run it, go to the synced directory. There should be some dummy files being saved there.

### Run Batch File in the scheduler
Once everything is setup, the last step is to run this batch file in a scheduler where it keeps running every 5 minutes. To do this, go to start and search for ‘Task Scheduler’. Run this Task Scheduler as an Administrator.
Click on ‘Create Task’ and a window for configuration will be opened. Give your task a name, click on Change User or Group button to select IoT User. Select ‘Run whether user is logged on or not’, check ‘Run with highest privileges’ and in the dropdown select Configure for Windows 10. Your general tab settings will look like following:

![image](https://user-images.githubusercontent.com/13793790/171642067-21b18d7e-853a-4cff-a891-dd555f3e1d99.png)

Click on Triggers tab, click on New to add a new trigger. Keep the start time almost 5 minute after the current time. Select Repeat Task Every: 5 Minutes for a duration of: Indefinitely. Check ‘Enabled’ Tick-box if not already checked. New Trigger settings should look like this:

![image](https://user-images.githubusercontent.com/13793790/171642137-f6cbc7ab-5826-432f-a8fd-c59408d16257.png)


Click on OK to add the trigger.
Select Actions tab and add a new action. Click on Browse and browse to the batch file edited in the previous step. 

![image](https://user-images.githubusercontent.com/13793790/171642233-a45428b9-6d56-4f9e-9858-8e37245e504a.png)
 
In conditions tab, deselect ‘Start the task only if the computer is on AC Power’. And click on OK.
