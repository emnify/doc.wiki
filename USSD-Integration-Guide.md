EMnify supports communication between endpoints and applications over USSD.

USSD stands for “Unstructured Supplementary Service Data” and allows the transport of small data volumes over the signalling channel. It does not need an active data connection nor does it incur SMS costs.

USSD dialogs are initiated from an endpoint by dialing a USSD code in the form of *XXX#, for all existing EMnify customer the USSD codes 100-109 are already preconfigured and they are ready to be used.

## USSD RestAPI

To integrate USSD with your backend server an API Callback URL needs to be configured in the corresponding service profile, USSD requests will be delivered as RestAPI Calls towards this URL.The USSD dialog between the endpoint and your application may continue over multiple messages and can be ended by both parties at any time.

You can find the details in our updated API Specification at
https://cdn.emnify.net/api/doc/EMnify-API-collapsible.html#endpoint-receiving-mo-ussd

The maximum size of a USSD message is 160 bytes. For GSM 7 Bit encoded messages this gives a limit of 182 characters. If you choose UCS2 encoding you will have a maximum of 80 characters available.

## MO USSD Flow

![MO USSD](images/ussd_mo_flow.png)

## AT Command

On your endpoint device the USSD request is initiated by sending an AT command to your GSM module, the general format is

    AT+CUSD=[<n>[,<str>[,<dcs>]]]

Parameter `n` is used to disable/enable the presentation of an unsolicited result code and the second parameter `str` is the USSD string to be send, that should be enclosed in double quotes. `dcs` is optional and indicates the data coding scheme to be used.

    AT+CUSD=1,"*100*123*567#"

This request would be send to USSD code 100 and carry the custom payload 123 and 567.

Please see 3GPP TS 27.007 for a complete documentation of this command, you can find it at http://www.3gpp.org/ftp/Specs/html-info/27007.htm
