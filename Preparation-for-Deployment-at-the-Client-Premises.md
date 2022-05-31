### Preparing the Configuration file for release
The current version of configuration file ([commit](https://github.com/musman2012/PAL_DC_Web/commit/bab73f77ac9e85a21a21816d8a668f54c044e32f)) is fully synced with the format provided in Wiki page and with the data sample we have
[QuickTestSample.log](https://github.com/musman2012/PAL_DC_Web/files/8806974/QuickTestSample.log). [This version](https://raw.githubusercontent.com/musman2012/PAL_DC_Web/bab73f77ac9e85a21a21816d8a668f54c044e32f/Logstash_conf_datasets/logstash-release-mw.conf) of configuration file is tested against the data mentioned earlier. One way to start preparing config file for client could be to download this configuration file and try testing it on the minimal data on the client's device before ingesting the real data.

Before using this configuration file at the client's machine, one change needs to be made at line 16:
```
  mutate {
      add_field => { "[@metadata][mw_index]" => "dev-mw-pal123" }
  }
```

`pal123` at the end of line needs to be changed with the client ID and the same ID would be used in S3 bucket created for that client which was generated while creating the client in dashboard. [This Trello card](https://trello.com/c/35NjULqa/71-config-file-finalizing) contains the details about configuration file preparation for deployment. 


> Item to do: How the client id is generated and at what other places it is being used.

### How to create a new client in Dashboard
Steps written here

### Creating the S3 bucket
Every client will have its own bucket which will be used for saving the recipe configurations for that client. These configurations will be synced with the client's device's folder using a script running within the device. The name of this bucket will be used (and will be updated for every client) in the script for calling the right bucket. 

### S3 Syncer Setup
Updating the configuration to call the right bucket and running it.

