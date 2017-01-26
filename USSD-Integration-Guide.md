EMnify supports communication between endpoints and applications over USSD.

USSD stands for “Unstructured Supplementary Service Data” and allows the transport of small data volumes over the signalling channel. It does not need an active data connection nor does it incur SMS costs.

EMnify's USSD Gateway serves subscriber initiated and network initiated USSD requests.
It supports:

  - Mobile initiated single USSD requests
  - Mobile initiated multiple USSD requests, including USSD menus
  - Network initiated single USSD requests
  - Network initiated multiple USSD requests, including USSD menus
  - Network initiated single notification USSD notifications
  - Network initiated multiple notification USSD notifications


An USSD dialog between the endpoint and your application may continue over multiple messages. It can be initiated and ended by both parties at any time.
A mobile initiates an USSD dialog by dialing an USSD code in the form of *XXX#. For all existing EMnify customers the USSD codes 100-109 are already preconfigured and they are ready to be used.

## USSD RestAPI

To integrate USSD with your backend server an API Callback URL needs to be configured in the corresponding service profile, USSD requests will be delivered as RestAPI Calls towards this URL. 

You can find the details in our updated API Specification at
https://cdn.emnify.net/api/doc/EMnify-API-collapsible.html#endpoint-receiving-mo-ussd

The maximum size of a USSD message is 160 bytes. For GSM 7 Bit encoded messages this gives a limit of 182 characters. If you choose UCS2 encoding you will have a maximum of 80 characters available.

## MO USSD Flow

![MO USSD Flow](images/mo_ussd_flow.png)

The format of the JSON body for initial MO message is:

    {
    	"ussd-begin": {
    		"endpoint": {
    			"id": 1,
    			"name": "Your Endpoint"
    		},
    		"message": {
    			"encoding": "default",
    			"body": "*101#"
    		},
    		"session-id": "b5136456-d18d-4605-a79d-8464cc9fabc1"
    	}
    }

The USSD string from/to core network and subscriber’s MS is embedded in the body of the message element.
The body may contain multiline text. In this case the new line symbol is escaped by `\n`, e.g. `Line1\nLine2\nLine3`.

The format of the response from the application server (and subsequent requests from USSD-GW if any) in case the dialog continues is:

    {
    	"ussd-continue": {
    		"message": {
    			"encoding": "default",
    			"body": "SomeText"
    		}
    	}
    }

In case the dialog ends we have: 

    {
    	"ussd-end": {
    		"message": {
    			"encoding": "default",
    			"body": "SomeText"
    		}
    	}
    }

When the dialog is continued we forward the responses from the MS as `ussd-continue` towards the application server as:

    {
    	"ussd-continue": {
    		"endpoint": {
    			"id": 1,
    			"name": "Your Endpoint"
    		},
    		"message": {
    			"encoding": "default",
    			"body": "Dialogue continued"
    		},
    		"session-id": "b5136456-d18d-4605-a79d-8464cc9fabc1"
    	}
    }

It is possible the USSD response from the MS to be absent. In that case the `message` element is not provided:

    {
    	"ussd-continue": {
    		"endpoint": {
    			"id": 1,
    			"name": "Your Endpoint"
    		},
    		"session-id": "b5136456-d18d-4605-a79d-8464cc9fabc1"
    	}
    }

When the dialog is terminated abnormally from the MS side the USSD-GW sends an `ussd-end` message to the application server:

    {
    	"ussd-end": {
    		"endpoint": {
    			"id": 1,
    			"name": "Your Endpoint"
    		},
    		"session-id": "b5136456-d18d-4605-a79d-8464cc9fabc1"
    	}
    }

## AT Command

On your endpoint device the USSD request is initiated by sending an AT command to your GSM module, the general format is

    AT+CUSD=[<n>[,<str>[,<dcs>]]]

Parameter `n` is used to disable/enable the presentation of an unsolicited result code and the second parameter `str` is the USSD string to be send, that should be enclosed in double quotes. `dcs` is optional and indicates the data coding scheme to be used.

    AT+CUSD=1,"*100*123*567#"

This request would be send to USSD code 100 and carry the custom payload 123 and 567.

Please see 3GPP TS 27.007 for a complete documentation of this command, you can find it at http://www.3gpp.org/ftp/Specs/html-info/27007.htm
