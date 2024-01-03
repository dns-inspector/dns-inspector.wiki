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

<img src="https://github.com/dns-inspector/dns-inspector/assets/1607109/e318781b-3bf2-4189-8b1a-e9ad92c88cb0" height="300" alt="A screenshot of DNS Inspector" />

_Tap to enlarge_

At the top is the query and response metadata sections

<img src="https://github.com/dns-inspector/dns-inspector/assets/1607109/e90fc290-0f69-4a37-ba8e-a9b42ccea605" width="600" alt="A screenshot of DNS Inspector" />

1. The **Message ID** is a number that identifies this DNS message.
1. The **Server Type & Address** the the same information you specified on the main view.
1. The **Response Code** is the status of this request. On "OK" result means success, an "NXDOMAIN" result means the name you queried is unknwon. Other result codes indicate other forms of errors.
1. The **Response Time** is the amount of time it took for the server to response. This includes connection time.

At the bottom is the question and answers.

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

## Settings View

<img src="https://github.com/dns-inspector/dns-inspector/assets/1607109/3aff1e2d-afb6-46dc-9336-6b6c1f666e39" height="300" alt="A screenshot of DNS Inspector" />

_Tap to enlarge_

The settings view lets you change how DNS Inspector behaves.

- **Remember recent queries** if enabled will store the last 10 queries on your device and show them on the main view. Turning this setting off will clear that list. This is on by default.
- **Remember last server** if enabled will store the last used DNS server on your device and pre-fill the inputs on the main view. Turning this setting off will forget the server. This is on by default.
- **Show TTL values as** controls if the TTL value of a DNS record are shown in absolute amount of seconds, or a relative amount of time. This is set to Relative by default.
- **Preset servers** _see next section._
- **Send traditional DNS requests using TCP** if enabled will prefer to use TCP rather than UDP when sending requests using traditional DNS. TCP is preferred as UDP has length limitations which may cause truncated results. This is on by default.

## Preset Servers

<img src="https://github.com/dns-inspector/dns-inspector/assets/1607109/14ea3528-9c78-4ced-958b-399109413db6" height="300" alt="A screenshot of DNS Inspector" />

_Tap to enlarge_

The preset servers list shows you any saved DNS servers that you wish to have quick access to on the main view. DNS Inspector comes with 3 default servers, which you can edit or delete.

To edit a server, tap on it from the list of preset servers. To delete a server, swipe towards the left on a server and then tap delete.

When editing a server, you will have to specify the server type and server address. These two fields are the same as they are from the main view.

<img src="https://github.com/dns-inspector/dns-inspector/assets/1607109/2e8f2cd3-715b-4b54-9159-39106afb4db1" width="600" alt="A screenshot of DNS Inspector" />
