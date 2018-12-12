The EMnify Data Streamer (EDS) allows you to receive real-time data streams with event and usage data of your endpoints and SIMs on your server or to push the data to one of the pre-integrated cloud services such as keen.io, DataDog, AWS Kinesis or AWS S3.

![EDS Overview](images/eds_v2_overview.png)

You can create up to 3 data streams.

## Configuration of EDS

Please log in to your EUI account and click on the "link" icon on the right/top corner, from there you have access to the data streams panel.

To configure a new data stream please perform the following actions:

* click on the action button "Add Data Stream"


![EDS Add Data Stream and Stream Type](images/eds_v2_add_data_stream_choose_type.png)

* choose the stream type
    * Usage Data
    * Event Data
    * Usage and Event Data combined in one stream

![EDS Add Data Stream and Stream Type](images/eds_v2_add_data_stream_choose_api.png)

* choose the API type, which can be
    * EMnify API
    * EMnify API (Bulk-mode)
    * keen.io
    * DataDog
    * AWS Kinesis
    * AWS S3
* depending on the API type further API keys and configuration parameters may be required (see below for configuration of the different integrations)
* check "Stream historic data" if you want to have past data send to your server, in this case the system will send you data up to 20 days old and it may take some time to catch up with live data
* click "Add Data Stream"

![EDS Data Streams Panel](images/eds_v2_data_streams_panel.png)

The new data stream will instantly become active and you can monitor its status on the info panel, the column "last result status" shows you the HTTP status code from the remote site. This should be 200 (OK) under normal condition, if the receiving part is down or the configuration is valid it will show 5XX errors.

At any time you can pause a stream (e.g. if you want to take down the receiving server for maintenance) and resume once convenient by using the action buttons right to the stream info.

If want to remove a data stream permanently please use the remove icon on the right, you will be asked to confirm this action.

You can create up to 3 data stream that will run in parallel, e.g. you can have a stream going to your monitoring system or data analytics platform and one to S3 for archiving at the same time.

## JSON format

If you choose to implement the EMnify API on your server then EDS will post data with the following JSON object:

## Bulk-Mode

If you select EMnify API in bulk-mode each HTTP Post will include an array of one or more objects like defined below.

### Event Data

#### Generic Event Data

Following properties are included in **all** events:

| Property               | Format        | Description                                        |
|:-----------------------|:--------------|:---------------------------------------------------|
| id                     | Numeric       | Unique identifier of this event, if multiple events with same id are received (e.g. due to transmission errors) these should be treated by the receiver as duplicates  |
| timestamp              | Timestamp     | Date/time when this event happened                 |
| event_type             | Nested Object | Type of the event, see below for details           |
| event_severity         | Nested Object | Severity of the event, see below for details       |
| event_source           | Nested Object | Source of the event, see below for details         |
| organisation           | Nested Object | Organisation associated with this event, see below for details               |
| alert                  | Boolean       | Event is a candidate to be alerted to an user      |
| description            | String        | Human readable description of the event           |

#### Optional Properties

Event types related to specific SIMs or Endpoints or User include the following **additional** properties:

| Property               | Format        | Description                                         |
|:-----------------------|:--------------|:---------------------------------------------------|
| imsi                   | Nested Object | Details of IMSI, see below for details (in a multi-IMSI 
| sim                    | Nested Object | Details of SIM, see below for details (in case of multi-IMSI configuration multiple different IMSIs may be reported for the same SIM)                      |   
| endpoint               | Nested Object | Details of Endpoint, see below for details         |


#### Additional data depending on Event Type

Where available the data streamer will send additional details, which are depending on the specific event type. This data is added in a nested object called "detail" and will include information on the actual used mobile network operator and country.

#### Details Object

| Property               | Format        | Description                                        |
|:-----------------------|:--------------|:---------------------------------------------------|
| id                     | Numeric       | Unique identifier of the actual used mobile network operator |
| name                   | String        | Name of the mobile network operator                |
| country                | Nested Object | Country of mobile network operator                 |
| country.id             | Numeric       | Unique identifier of the country                   |
| country.name           | String        | Name of country                                    |
| country.country_code   | String        | Country code                                       |
| country.mcc            | String        | Mobile Country Code (MCC)                          |
| country.iso_code       | String        | ISO code                                           |
| pdp_context            | Nested Object | PDP Context Details                                |
| volume                 | Nested Object | Volume consumed in PDP Context                     |
| volume.rx              | Number with up to 6 decimal places | Downstream Volume in MB                            |
| volume.tx              | Number with up to 6 decimal places | Upstream Volume in MB.                             |
| volume.total           | Number with up to 6 decimal places | Total volume                                       |
	
	
#### PDP Context

| Property                      | Format        | Description                                        |
|:------------------------------|:--------------|:---------------------------------------------------|
| pdp_context_id                | String        | Unique identifier of this PDP context              |
| tunnel_created                | Timestamp     | Date/time when this PDP context was created        |
| gtp_version                   | String        | GTP Version, 1 or 2                                |
| ggsn_control_plane_ip_address | String        | IP Address of GGSN/PGW Control Plane               |
| ggsn_data_plane_ip_address    | String        | IP Address of GGSN/PGW Data Plane                  |
| sgsn_control_plane_ip_address | String        | IP Address of SGSN/SGW Control Plane               |
| sgsn_data_plane_ip_address    | String        | IP Address of SGSN/SGW Data Plane                  |
| region                        | String        | Region where Data Plane is located                 |
| breakout_ip                   | String        | IP Address used for Internet Breakout              |
| apn                           | String        | Access Point Name (APN)                            |
| nsapi                         | Integer       | Network Service Access Point Identifier (NSAPI)    |
| ue_ip_address                 | String        | IP address assigned to Endpoint                    |
| imeisv                        | String        | IMEISV                                             |
| mcc                           | String        | Mobile Country Code (MCC)                          |
| mnc                           | String        | Mobile Network Code (MNC)                          |
| lac                           | Integer       | Location Area Code (LAC)                           |
| sac                           | Integer       | Service Area code (SAC)                            |
| rac                           | Integer       | Routing Area code (RAC)                            |
| ci                            | Integer       | Cell Identification (CI)                           |
| rat_type                      | Integer       | Radio Access Type (RAT) (1=3G, 2=2G, 3=WLAN, 4=GAN, 5=HSPA+, 6=4G) |


#### Organisation Object

| Property               | Format        | Description                                        |
|:-----------------------|:--------------|:---------------------------------------------------|
| id                     | Numeric       | Unique identifier of this organisation             |
| name                   | String        | Name of Organisation                               |

#### User Object

| Property               | Format        | Description                                        |
|:-----------------------|:--------------|:---------------------------------------------------|
| id                     | Numeric       | Unique identifier of this user                     |
| username               | String        | Username e.g. email address                        |
| name                   | String        | Realname of user                                   |

#### IMSI Object

| Property               | Format        | Description                                        |
|:-----------------------|:--------------|:---------------------------------------------------|
| id                     | Numeric       | Unique identifier of this IMSI                     |
| imsi                   | String        | International mobile subscriber identity (IMSI)    |
| import_date            | Timestamp     | Date/Time this IMSI was provisioned                |

#### SIM Object

| Property               | Format        | Description                                        |
|:-----------------------|:--------------|:---------------------------------------------------|
| id                     | Numeric       | Unique identifier of this SIM                      |
| iccid                  | String        | Integrated Circuit Card identifier (ICCID) *without* checksum digit             |
| msisdn                 | String        | MSISDN                                              |
| production_date        | Timestamp     | Date/Time this SIM chip was produced                |

#### Endpoint Object

| Property               | Format        | Description                                        |
|:-----------------------|:--------------|:---------------------------------------------------|
| id                     | Numeric       | Unique identifier of this Endpoint                 |
| name                   | String        | Configured name of this endpoint                   |
| ip_address             | String        | IP Address assigned to this Endpoint               |
| tags                   | String        | Tags assigned to this Endpooint                    |
| imei                   | String        | International mobile equipment identity (IMEI)     |

#### Event Types

| Id            | Description                       |
|:--------------|:----------------------------------|
|             0 | Generic                           |
|             1 | Update location                   |
|             2 | Update GPRS location              |
|             3 | Create PDP Context                |
|             4 | Update PDP Context                |
|             5 | Delete PDP Context                |
|             6 | User authentication failed        |
|             7 | Application authentication failed |
|             8 | SIM activation                    |
|             9 | SIM suspension                    |
|            10 | SIM deletion                      |
|            11 | Endpoint blocked                  |
|            12 | Organisation blocked              |
|            13 | Support Access                    |
|            14 | Multi-factor Authentication       |
|            15 | Purge location                    |
|            16 | Purge GPRS location               |
|            17 | Self-Signup                       |
|            18 | Threshold reached                 |
|            19 | Quota used up                     |

#### Severity Levels

| Id            | Description                       |
|:--------------|:----------------------------------|
|             0 | INFO                              |
|             1 | WARN                              |
|             2 | CRITICAL                          |

#### Event Source

| Id            | Description                       |
|:--------------|:----------------------------------|
|             0 | Network                           |
|             1 | Policy Control                    |
|             2 | API                               |

#### Sample Event Data

##### Update Location Event Sample

	{
		"id": 201370709,
		"alert": false,
		"description": "New location received from VLR for IMSI='90143012345678912345', now attached to VLR='491720013095'.",
		"timestamp": "2017-10-26T07:28:00.000+0000",
		"event_type": {
			"id": 1,
			"description": "Update location"
		},
		"event_source": {
			"id": 0,
			"description": "Network"
		},
		"event_severity": {
			"id": 0,
			"description": "Info"
		},
		"organisation": {
			"id": 839921,
			"name": "Demo Company"
		},
		"endpoint": {
			"id": 8638726,
			"name": "GPS Tracker",
			"ip_address": "100.96.234.249",
			"tags": null,
			"imei": "3577620833012201"
		},
		"imsi": {
			"id": 205672,
			"imsi": "90143012345678912345",
			"import_date": "2016-12-27T10:09:23.000+0000"
		},
		"sim": {
			"id": 274887,
			"iccid": "8988303001234567890",
			"production_date": "2016-12-27T10:09:23.000+0000"
		},
		"detail": {
			"id": 3,
			"name": "Vodafone",
			"country": {
				"id": 74,
				"name": "Germany",
				"country_code": "49",
				"mcc": "262",
				"iso_code": "de"
			},
			"tapcode": [{
				"id": 2,
				"tapcode": "DEUD2"
			}],
			"mnc": [{
				"id": 3,
				"mnc": "02"
			}]
		}
	}

##### Create PDP Context Event Sample

    {
    	"sim": {
    		"iccid": "8988303001234567890",
    		"id": "938921"
    	},
    	"alert": 0,
    	"organisation": {
    		"name": "Demo Company",
    		"id": 839921
    	},
    	"event_type": {
    		"id": 3,
    		"description": "Create PDP Context"
    	},
    	"description": "New PDP Context successfully activated with SGSN CP=10.99.99.82, DP=10.99.99.82.",
    	"event_source": {
    		"name": "Network",
    		"id": 0
    	},
    	"detail": {
    		"country": {
    			"iso_code": "de",
    			"country_code": "49",
    			"name": "Germany",
    			"id": 74,
    			"mcc": "262"
    		},
    		"pdp_context": {
    			"sgsn_data_plane_ip_address": "10.99.99.82",
    			"rac": null,
    			"sac": null,
    			"rat_type": null,
    			"pdp_context_id": "39844983",
    			"imsi": "90143012345678912345",
    			"lac": null,
    			"ci": null,
    			"rx_teid": "8265583",
    			"sgsn_control_plane_ip_address": "10.99.99.82",
    			"tunnel_created": "2017-08-24T09:16:30",
    			"imeisv": null,
    			"apn": "test",
    			"tx_teid_data_plane": 1,
    			"ue_ip_address": "10.194.50.63",
    			"ggsn_data_plane_ip_address": "10.99.99.81",
    			"mcc": "262",
    			"nsapi": 0,
    			"gtp_version": "1",
    			"ggsn_control_plane_ip_address": "10.99.99.81",
    			"mnc": "01",
    			"tx_teid_control_plane": 1
    		},
    		"name": "T-Mobile",
    		"id": 2
    	},
    	"timestamp": "2017-08-24 09:16:30",
    	"event_severity": {
    		"id": 0,
    		"description": "INFO"
    	},
    	"id": 846,
    	"endpoint": {
    		"name": "GPS Tracker",
    		"id": "1239921"
    	}
    }

##### Delete PDP Context Event Sample

	{
		"id": 201370702,
		"alert": false,
		"description": "PDP Context deleted.",
		"timestamp": "2017-10-26T07:27:59.000+0000",
		"event_type": {
			"id": 5,
			"description": "Delete PDP Context"
		},
		"event_source": {
			"id": 0,
			"description": "Network"
		},
		"event_severity": {
			"id": 0,
			"description": "Info"
		},
		"organisation": {
			"id": 839921,
			"name": "Demo Company"
		},
		"endpoint": {
			"id": 8427408,
			"name": "GPS Tracker",
			"ip_address": "10.194.50.63",
			"tags": null,
			"imei": "8988303001234567890"
		},
		"imsi": {
			"id": 372566,
			"imsi": "90143012345678912345",
			"import_date": "2017-03-15T21:46:01.000+0000"
		},
		"sim": {
			"id": 319318,
			"iccid": "8988303001234567890",
			"production_date": "2017-03-15T21:46:01.000+0000"
		},
		"detail": {
			"id": 48,
			"name": "SFR Cegetel",
			"volume": {
				"rx": 0.012671,
				"tx": 0.01148,
				"total": 0.024151
			},
			"pdp_context": {
				"mcc": "310",
				"tunnel_created": "2017-12-11T05:49:29",
				"ggsn_control_plane_ip_address": "185.57.216.37",
				"pdp_context_id": "162094787",
				"imeisv": "8988303001234567890",
				"region": "eu-west-1",
				"lac": 40484,
				"sac": 61142,
				"rat_type": 1,
				"gtp_version": "1",
				"ue_ip_address": "100.105.197.47",
				"mnc": "260",
				"sgsn_data_plane_ip_address": "216.155.166.169",
				"ci": null,
				"apn": null,
				"tx_teid_control_plane": 2667756875,
				"rx_teid": 2720724,
				"rac": null,
				"imsi": "90143012345678912345",
				"sgsn_control_plane_ip_address": "216.155.165.232",
				"nsapi": 6,
				"breakout_ip": null,
				"ggsn_data_plane_ip_address": "185.57.216.37",
				"tx_teid_data_plane": 3095978
			},
			"country": {
				"id": 68,
				"name": "France",
				"country_code": "33",
				"mcc": "208",
				"iso_code": "fr"
			}
		}
	}

##### User authentication failed Event Sample
	
	{
		"id": 201388127,
		"alert": false,
		"description": "Failed authentication request from 'user@company.com', Reason: Invalid password from IP 9.9.9.9",
		"timestamp": "2017-10-26T07:42:00.000+0000",
		"event_type": {
			"id": 6,
			"description": "User authentication failed"
		},
		"event_source": {
			"id": 2,
			"description": "API"
		},
		"event_severity": {
			"id": 1,
			"description": "Warn"
		},
		"organisation": {
			"id": 839921,
			"name": "Demo Company"
		},
		"user": {
			"id": 84993,
			"username": "user@company.com",
			"name": "Scott Tiger"
		}
	}

### Usage Data

#### Usage Data Properties

| Property               | Format        | Description                                 |
|:-----------------------|:--------------|:--------------------------------------------|
| id                     | Numeric                            | Unique identifier of this transaction       |
| cost                   | Number with up to 6 decimal places | Cost calculation of reported traffic volume |
| currency.id            | Numeric       | Unique identifier of currency of indicated cost    |
| currency.code          | ISO 4217      | Currency Code                      |
| start_timestamp        | UTC Timestamp | Start time of traffic measurement                  |
| end_timestamp          | UTC Timestamp | End time of traffic measurement                    |
| volume.rx              | Number with up to 6 decimal places | Downstream traffic (MB) received by the endpoint   |
| volume.tx              | Number with up to 6 decimal places | Upstream traffic (MB) send by the endpoint     |
| volume.total           | Number with up to 6 decimal places | Total traffic consumed                   |
| imsi                   | 15 digits numeric string                 | Currently used IMSI                      |
| endpoint.id            | Numeric | Unique identifier of endpoint                                             |
| sim.id                 | Numeric | Unique identifier of SIM                                                  |
| sim.iccid              | 19 digits numeric string | ICCID of SIM                                       |
| organisation.id        | Numeric | Unique identifier of organisation                  |
| organisation.name      | String  | Name of organisation                               |
| operator.id            | Numeric | Unique identifier of visited operator              |
| operator.name          | String  | Name of that mobile operator                       |
| operator.country.id    | Numeric | Unique identifier of visited country               |
| operator.country.name  | String  | Name of visited country                            |
| tariff.id              | Numeric | Unique identifier of applied tariff                |
| tariff.name            | String  | Name of Tariff                                     |
| tariff.ratezone.id     | Numeric | Unique identifier of applied ratezone              |
| tariff.ratezone.name   | String  | Name of Ratezone                                   |
| traffic_type.id        | Numeric | Unique identifier of traffic type                  |
| traffic_type.name      | String  | Name of traffic type                               |

#### Usage Data JSON Sample

    {
    	"cost": 0.00558275,
    	"id": 174321498,
    	"operator": {
        		"id": 4,
    		"name": "EPlus",
    		"country": {
    			"id": 74,
    			"name": "Germany"
    		}
    	},
    	"organisation": {
    		"id": 399921,
    		"name": "Test"
    	},
    	"tariff": {
    		"ratezone": {
    			"id": 83,
    			"name": "Europe_I"
    		},
    		"id": 64,
    		"name": "Global Pro I"
    	},
    	"traffic_type": {
    		"id": 5,
    		"name": "Data"
    	},
    	"endpoint": {
    		"id": 8392037
    	},
    	"imsi": "901430999910777",
    	"volume": {
    		"rx": 0.0138,
    		"tx": 0.008531,
    		"total": 0.022331
    	},
    	"start_timestamp": "2017-03-19 21:06:33",
    	"sim": {
    		"iccid": "8988303000000011085",
    		"id": 233746
    	},
    	"currency": {
    		"symbol": "",
    		"code": "EUR",
    		"id": 1
    	},
    	"end_timestamp": "2017-03-19 21:21:23"
    }


## Integrations with external services

### keen.io

keen.io offers APIs for streaming, analyzing, and embedding rich data (http://www.keen.io) and integrates nicely with EDS.

You can get EDS running with keen.io in minutes to run your first queries and build dashboards, following steps are required:

* Create a keen.io user account
* Create a new project, e.g. "EMnify Data Stream"
* In the project settings go to "Access" to find your project id and write key
![EDS keen.io access data ](images/eds_keenio_access_data.png)
* Log on to the EUI and add a keen.io stream
![EDS keen.io add stream ](images/eds_keenio_add_data_stream.png)

Shortly after the stream is created you will see first data arriving, which you can explore on keen.io on the "streams" tab.

Depending on the stream type you selected there will one or two streams appear with the following names:

* EMnifyEventData
* EMnifyUsageData

You choose the data collection, e.g. "EMnifyUsageData" and click on "Last 10 Events Streamed" to see the live data coming in.

![EDS keen.io add stream ](images/eds_keenio_event_stream_status.png)

### DataDog

DataDog provides real-time performance monitoring (https://www.datadoghq.com). In conjunction with EDS it allows you to collect and analyse metrics about the usage of your endpoints and SIM cards, you can create dashboards and trigger alerts on certain situations.

* Create a DataDog user account
* Go to "Integrations" and "APIs" from the left navbar and generate a new Application Key
* Log on to the EUI and add a DataDog stream
![EDS DataDog add stream ](images/eds_datadog_add_data_stream.png)

Shortly after the stream is created you will see first data arriving, in the DataDog explorer you can check the incoming data and then you can start to create dashboards.

Following metrics are provided

* endpoint.volume
* endpoint.volume_tx
* endpoint.volume_rx
* endpoint.cost

### AWS Kinesis

* Log on to your AWS account
* Switch to region "eu-west-1"
* Go to "Kinesis" and create one or two new streams
    * event data will be delivered to stream called "EMnifyEventData"
    * usage data will be delivered to stream called "EMnifyUsageData"
* Go to "IAM" and create a new user limited to Kinesis server and that stream
    * you will need to create and store the Access Key and Secret Key
* Log on to EUI and add a Kinesis Data Stream
![EDS Kinesis add stream ](images/eds_kinesis_add_data_stream.png)

Currently only region "eu-west-1" is supported by EDS.

### AWS S3

* Log on to your AWS account
* Switch to region "eu-west-1"
* Go to "S3" and create a new bucket
* Go to "IAM" and create a new user limited to that S3 bucket
    * you will need to create and store the Access Key and Secret Key
* Log on to EUI and add a S3 Data Stream
![EDS S3 add stream ](images/eds_s3_add_data_stream.png)

Shortly after the stream is created you will see CSV files arriving in your S3 bucket:

* Filename format **events_YYYYMMDD_HHmmss.csv** will be used for event data
* Filename format **cdr_YYYYMMDD_HHmmss.csv** will be used for usage data

![EDS S3 bucket](images/eds_s3_bucket_sample.png)

### Salesforce

With the data streamer Salesforce configuration you are able to stream your event data into your Salesforce account.

The Salesforce concept that is applied here are Platform Events, a concept made for streaming data between external apps and Salesforce.
You will find more information to Platform Events and how to implement them in the link below.

https://resources.docs.salesforce.com/212/latest/en-us/sfdc/pdf/platform_events.pd

Use cases can be delegating customer notifications to Salesforce by sending events like threshold / limit reaches / sim activation 
to your Salesforce account and apply rules there to process them following corporate standards.

You should consider configuring this data streamer type for selected event types only as there are limits on the number of 
events supported. For example Location Updates or PDP Contexts can be extremly frequent events and probably 
not the typical use-case to process in Salesforce.

To prepare your Salesforce system to receive our event stream you need to perform the following steps:

* Setup a connected app in salesfoce which will provide your client id and client secret
* Obtain a refresh token via Oauth2 to grant the data streamer access to you Salesforce platform event stream
* Create a new platform event in your Salesforce account 

Afterwards add the following custom fields and assign them to your previously created platform event.

![EDS Salesforce fields ](images/eds_salesforce_fields.png)

Now you can configure you Salesforce event stream in EUI.
Your platform event name will be reflected as event stream name.

![EDS S3 add stream ](images/eds_salesforce_add_data_stream.png)