## AEM Salesforce Commerce integrations setup instructions
This section will cover how to successfully set up and configure the AEM integration with a SFCC Sandbox

### Requirements
* AEM 6.4 instance
* SFCC Instance

_Please be careful for all steps containing SFCC user id's and passwords. If a wrong password is used (especially for the sandbox admin user) the account get locked on SFCC and needs to be unlocked first!_

## Installation & Initial Configuration Steps

### AEM Installation
* Install and start AEM Quickstart as author instance
* Build the project
* Install the main connector content package `cq-commerce-demandware-content`
* Optionally install the sample content package `cq-commerce-demandware-sample-content`

### AEM Configuration
The server connection between AEM and the SFCC Sandbox needs to be configured. Most of the configuration is already preconfigured to work with the provided optional `cq-commerce-demandware-sample-content` package using default paths, libraries, etc. If the connector is used with other sites and libraries, these need to be updated and adopted.

### Connect AEM with SFCC instance

* To configure the SFCC sandbox endpoint go to Felix OSGI console (http://localhost:4502/system/console/configMgr)
* Configure "SFCC Client" to set instance endpoint and SSL protocol, the endpoint must contain the SFCC instance hostname only, not protocol etc.
* SSL must be TSLv1.1 or higher

Screen Shot 2016-02-16 at 15.11.27.png
* Configure "Demandware TransportHandler Plugin for WebDAV"
* Set the WebDAV user and password

Screen Shot 2016-02-16 at 15.11.17.png 

### Configure content replication
* Go to: http://localhost:4502/etc/replication/agents.author/demandware.html
* Check if the replication agent is enabled.
* The replication agent is configured to info log level by default. If something doesn't work or you need more information, you can switch to debug log level.

### Configure OAuth
The OAuth client is configured to work with a SFCC developer sandbox instance using default credentials. For staging and productions systems the OAuth clients needs to be configured with appropriate client id & password.

* Go to http://localhost:4502/system/console/configMgr
* Configure the "Demandware Access Token Provider" (For SFCC developer sandbox usage the values should be fine, for other instances provide your client id and password.)

### Initial template provisioning 
The following wizard is part of the optional sample package. It is provided as is as part of the demo content package to help with quickly setting up the SiteGenesis demo pages.

* Go to http://localhost:4502/etc/demandware/init.html
* Click "Edit" and verify the correct username & password!
* Click in "Initialize"
* Login to SFCC WebDAV folder and check for published template files

Screen Shot 2015-11-30 at 10.43.36.png