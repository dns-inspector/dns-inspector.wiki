This document will explain how to use DNS Inspector.

## Main View

The main view of the app is where you can create a new DNS query and see your most recent queries.

<img src="https://github.com/dns-inspector/dns-inspector/assets/1607109/5519c641-6f29-42f1-b4e7-a3157184b953" height="300" alt="A screenshot of DNS Inspector" />

_Tap to enlarge_

There are 5 input controls:

<img src="https://github.com/dns-inspector/dns-inspector/assets/1607109/c9fff7cb-bac3-49b3-9143-1563f47d2d8f" width="600" alt="A screenshot of DNS Inspector" />

1. The **Record Type** specifies which DNS record type to query for. Tap this to select from a list.
1. The **Server Type** specifies the protocol to use when communicating with the DNS server. Supported options are:
   - DNS: For traditional DNS
   - HTTPS: For DNS over HTTPS (DoH)
   - TLS: For DNS over TLS (DoT)
1. The **Name** text field is where you specify the resource name for your query.
1. The **Server Address** text field is where you specify the address of the DNS server. For traditional DNS and DNS over TLS you should specify an IP address, for DNS over HTTPS you should specify a URL. The `https://` prefix is assumed.
1. The **Preset Servers** button lets you select from any one of your saved servers.

## Results View

The results view shows you the results of a DNS query.

<img src="https://github.com/user-attachments/assets/6df4180b-f3b8-483b-967d-86a0658dbfc2" height="300" alt="A screenshot of DNS Inspector" />

_Tap to enlarge_

At the top is the query and response metadata sections

<img src="https://github.com/dns-inspector/dns-inspector/assets/1607109/e90fc290-0f69-4a37-ba8e-a9b42ccea605" width="600" alt="A screenshot of DNS Inspector" />

1. The **Message ID** is a number that identifies this DNS message.
1. The **Server Type & Address** the the same information you specified on the main view.
1. The **Response Code** is the status of this request. On "OK" result means success, an "NXDOMAIN" result means the name you queried is unknwon. Other result codes indicate other forms of errors.
1. The **Response Time** is the amount of time it took for the server to response. This includes connection time.

The value of the response code indicates information about the result of the DNS query.

|Response Code|Description|
|-|-|
|NOERROR|Indicates a normal, successful response. This is the desired response code.|
|FORMERR|Indicates an error with the query.|
|SERVFAIL|Indicates an error occurred on the DNS server.|
|NXDOMAIN|Indicates the DNS server was unable locate any records for the given query.|
|REFUSED|Indicates the DNS server has refused to respond to your query.|

Other response codes may appear, these map directly to DNS response codes.

Below the metadata is the question and answers.

<img src="https://github.com/dns-inspector/dns-inspector/assets/1607109/4aca5151-56df-4f14-a1b6-36b9fbec7576" width="600" alt="A screenshot of DNS Inspector" />

The question section describes what information DNS Inspector sent to the DNS server.

1. The **Question Resource Name** will be the name of your query. A trailing period is always added.
1. The **Question Resource Type** is the record type of your query.
1. The **Question Class** is fixed to always `IN`. DNS Inspector does not support other types of classes.

The answer section will contain 0 or more answers to your query.

1. The **Answer Resource Name** will be the name of the resource. This typically matches the name in your query, but not always.
1. The **Answer Data** will show the actual data for this record. The data displayed may be an IP address, domain name, or other structured information. DNS Inspector will attempt to parse the record data and display it appropriately. If it cannot parse the data, a hexadecimal string will be shown instead.
1. The **Answer Resource Type** is the record type of this answer.
1. The **Answer Class** is the class of this answer. This should always be `IN`.
1. The **Response TTL** is the time to live value for this answer. This value can be displayed in a relative time or absolute unit of seconds.

### DNSSEC Information

Below the questions and answers is DNSSEC information. DNSSEC provides authentication for DNS response data. DNS Inspector will indicate if the zone does or does not support DNSSEC based on if the response included signature data.

<img src="https://github.com/user-attachments/assets/095b2c6a-e0a0-4d3d-8106-642f0f24885f" width="600" alt="A screenshot of DNS Inspector" />

Tapping on "View DNSSEC Information" will open the DNSSEC results view. When this view opens, DNS Inspector will begin to perform full DNSSEC validation for the response. This validation will, in the following order:

1. Validate the signatures of the original response
1. Fetch DNSKEY and DS records for all parent zones
1. Establish the chain of trust up to the root zone

<img src="https://github.com/user-attachments/assets/5b3bfda5-3264-4976-853d-39cf492066ef" height="300" alt="A screenshot of DNS Inspector" />

_Tap to enlarge_

The top of the DNSSEC results view shows the result of the signature validation and trust chain test. Signature validation indicates if all message data matches the provided signatures, and trust chain indicates if the signing keys used for those signatures form a valid chain up to the root zone's key.

## About View

<img src="https://github.com/user-attachments/assets/f7d38e35-49af-4f40-95da-659c926123a7" height="300" alt="A screenshot of DNS Inspector" />

_Tap to enlarge_

The about view includes information about the app and options for support.

Verbose logging controls how much information DNS Inspector records to log files. By default this is disabled and only error information is included, but when verbose logging is enabled, much more information is included. You should only enable verbose logging when instructed by DNS Inspector support for troubleshooting issues.

## Options View

<img src="https://github.com/user-attachments/assets/96c4b447-c56b-4755-8734-d0e293621755" height="300" alt="A screenshot of DNS Inspector" />

_Tap to enlarge_

The options view lets you change how DNS Inspector behaves.

### General

- **App language** allows you to select from one of the supported languages of DNS Inspector. By default, DNS Inspector will try to select the most appropriate language for you.
- **Preset servers** allows you to add or remove preset DNS servers.

### Appearance & Behaviour

- **Remember recent queries** if enabled will store the last 10 queries on your device and show them on the main view. Turning this setting off will clear that list. This is on by default.
- **Remember last server** if enabled will store the last used DNS server on your device and pre-fill the inputs on the main view. Turning this setting off will forget the server. This is on by default.
- **Show DNS record description** if enabled will show a brief description of the DNS record type in the result view.
- **Show TTL values as** controls if the TTL value of a DNS record are shown in _absolute_ amount of seconds, or a _relative_ amount of time. This is set to Relative by default.

### Network

- **Send traditional DNS requests using TCP** if enabled will prefer to use TCP rather than UDP when sending requests using traditional DNS. TCP is preferred as UDP has length limitations which may cause truncated results. This is on by default.
- **Connection timeout** controls the amount of time in seconds that DNS Inspector will wait before giving up when performing a query. Set this value to 0 to disable the timeout. The default timeout value is 5 seconds.

## Preset Servers

<img src="https://github.com/dns-inspector/dns-inspector/assets/1607109/14ea3528-9c78-4ced-958b-399109413db6" height="300" alt="A screenshot of DNS Inspector" />

_Tap to enlarge_

The preset servers list shows you any saved DNS servers that you wish to have quick access to on the main view. DNS Inspector comes with 3 default servers, which you can edit or delete.

To edit a server, tap on it from the list of preset servers. To delete a server, swipe towards the left on a server and then tap delete.

When editing a server, you will have to specify the server type and server address. These two fields are the same as they are from the main view.

<img src="https://github.com/dns-inspector/dns-inspector/assets/1607109/2e8f2cd3-715b-4b54-9159-39106afb4db1" width="600" alt="A screenshot of DNS Inspector" />
