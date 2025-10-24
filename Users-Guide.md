This document will explain how to use DNS Inspector.

## Main View

The main view of the app is where you can create a new DNS query and see your most recent queries.

<img height="300" alt="Simulator Screenshot - iPhone 17 Pro - 2025-10-24 at 15 32 24" src="https://github.com/user-attachments/assets/e1cf7f99-0172-4096-b5ec-9e13529a1ada" />

_Tap to enlarge_

There are 5 input controls:

<img src="https://github.com/dns-inspector/dns-inspector/assets/1607109/c9fff7cb-bac3-49b3-9143-1563f47d2d8f" width="600" alt="A screenshot of DNS Inspector" />

1. The **Record Type** specifies which DNS record type to query for. Tap this to select from a list.
1. The **Server Type** specifies the protocol to use when communicating with the DNS server. These values are described below. Supported options are:
   - DNS: For traditional DNS
   - HTTPS: For DNS over HTTPS, also known as DoH
   - TLS: For DNS over TLS, also known as DoT
   - QUIC: For DNS over QUIC, also known as DoQ
1. The **Name** text field is where you specify the resource name for your query.
1. The **Server Address** text field is where you specify the address of the DNS server. For traditional DNS and DNS over TLS you should specify an IP address, for DNS over HTTPS you should specify a URL. The `https://` prefix is assumed.
1. The **Preset Servers** button lets you select from any one of your saved servers.

|Type|Description|
|-|-|
|DNS|The traditional DNS protocol as described in RFC-1035. Messages are sent to a DNS server designated by its IP address on TCP or UDP port 53. Traditional DNS is not encrypted.|
|HTTPS|DNS over HTTPS as described in RFC-8484. Messages are sent to a DNS server designated by a HTTPS URL. DNS over HTTPS is encrypted.|
|TLS|DNS over TLS as described in RFC-7858. Messages are sent to a DNS server designated by its IP address on TCP port 853. DNS over TLS is encrypted.|
|QUIC|DNS over QUIC as described in RFC-9250. Messages are sent to a DNS server designated by its IP address on UDP port 853. DNS over QUIC is encrypted.|

## Results View

The results view shows you the results of a DNS query.

<img src="https://github.com/user-attachments/assets/6df4180b-f3b8-483b-967d-86a0658dbfc2" height="300" alt="A screenshot of DNS Inspector" />

_Tap to enlarge_

At the top is the query and response metadata sections

<img src="https://github.com/dns-inspector/dns-inspector/assets/1607109/e90fc290-0f69-4a37-ba8e-a9b42ccea605" width="600" alt="A screenshot of DNS Inspector" />

1. The **Message ID** is a number that identifies this DNS message. For queries sent using DNS over HTTPS (DoH) this number will always be 0.
1. The **Server Type & Address** the same information you specified on the main view.
1. The **Response Code** is the status of this request. On "OK" result means success, an "NXDOMAIN" result means the name you queried is unknown. Other result codes indicate other forms of errors which are documented below.
1. The **Response Time** is the amount of time it took for the server to response. This includes connection time.

The value of the response code indicates information about the result of the DNS query.

|Response Code|Description|
|-|-|
|OK|Indicates a normal, successful response. This is the desired response code.|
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

By default, DNS Inspector always requests DNSSEC signatures. If a DNS response did not include these signatures, the DNSSEC section will be greyed out. If a DNS response did include these signatures, you may tap on "View DNSSEC Information" to see more details.

<img src="https://github.com/user-attachments/assets/095b2c6a-e0a0-4d3d-8106-642f0f24885f" width="600" alt="A screenshot of DNS Inspector" />

Tapping on "View DNSSEC Information" will open the DNSSEC results view. When this view opens, DNS Inspector will begin to perform full DNSSEC validation for the response. This validation will, in the following order:

1. Validate the signatures of the original response, which ensures that the data of the response has not been tampered with.
1. Fetch DNSKEY and DS records for all parent zones, which is required to verify the authenticity of the signatures.
1. Establish the chain of trust up to the root zone, which is required to verify the authenticity of the DNSKEY and DS records.

<img src="https://github.com/user-attachments/assets/5b3bfda5-3264-4976-853d-39cf492066ef" height="300" alt="A screenshot of DNS Inspector" />

_Tap to enlarge_

The top of the DNSSEC results view shows the result of the signature validation and trust chain test. A valid signature means that none of the data has been tampered with. A trusted chain means that the signatures themselves are authentic.

## Domain Information (WHOIS)

When on the results view, tapping the "..." button in the top toolbar lets you view domain ownership information, also known as WHOIS.

DNS Inspector will perform a recursive WHOIS query for the domain specified in the DNS query. DNS Inspector will first contact the authoritative WHOIS server associated with the top-level-domain (TLD) of the host. For example, when performing a WHOIS lookup for `example.com`, DNS Inspector will send the query to the WHOIS server for `com`, as that is the top-level-domain.

If the response to the WHOIS query indicates a further server may know more information, DNS Inspector will follow through and submit the query to that server as well.

<img height="300" alt="A screenshot of DNS Inspector" src="https://github.com/user-attachments/assets/27c68c66-4f48-4c1a-b9c7-b78cfca269b5" />

The responses to all queries are shown as a list. Tapping "View All" will show the full response to the WHOIS query.

**Important:** Not all TLDs support WHOIS, and some servers may refuse to respond to WHOIS queries. WHOIS data is provided on a best-effort basis, with no guarantee of accuracy or availability. WHOIS data is not secure or authenticated, meaning the data can be tampered or manipulated without any indication.

## About View

<img height="300" alt="A screenshot of DNS Inspector" src="https://github.com/user-attachments/assets/44a36873-9900-445d-bcea-636b6eef67cd" />

_Tap to enlarge_

The about view includes information about the app and options for support.

Verbose logging controls how much information DNS Inspector records to log files. By default this is disabled and only error information is included, but when verbose logging is enabled, much more information is included. You should only enable verbose logging when instructed by DNS Inspector support for troubleshooting issues.

## Options View

<img src="https://github.com/user-attachments/assets/96c4b447-c56b-4755-8734-d0e293621755" height="300" alt="A screenshot of DNS Inspector" />

_Tap to enlarge_

The options view lets you change how DNS Inspector behaves.

### General

- **App language** allows you to select from one of the supported languages of DNS Inspector. By default, DNS Inspector will try to select the most appropriate language for you from the available localizations.
- **Preset servers** allows you to add or remove preset DNS servers.
- **App Icon** allows you to select a different icon for the app.

### Appearance & Behaviour

- **Remember recent queries** if enabled will store the most recent queries on your device and show them on the main view. Turning this setting off will clear that list. This is on by default.
- **Maximum History Size** if _Remember recent queries_ is enabled then you can specify the maximum number of queries that will be saved to your device. The default is 5.
- **Remember last server** if enabled will store the last used DNS server on your device and pre-fill the inputs on the main view. Turning this setting off will forget the server. This is on by default.
- **Show DNS record description** if enabled will show a brief description of the DNS record type in the result view.
- **Show TTL values as** controls if the TTL value of a DNS record are shown in _absolute_ amount of seconds, or a _relative_ amount of time. This is set to Relative by default.

### Network

- **Send traditional DNS requests using TCP** if enabled will prefer to use TCP rather than UDP when sending requests using traditional DNS. TCP is preferred as UDP has length limitations which may cause truncated results. This is on by default.
- **Connection timeout** controls the amount of time in seconds that DNS Inspector will wait before giving up when performing a query. Set this value to 0 to disable the timeout. The default timeout value is 5 seconds.

## Preset Servers

<img height="300" alt="A screenshot of DNS Inspector" src="https://github.com/user-attachments/assets/c541d82a-40a5-458b-8d1f-6c1fbf0961e3" />

_Tap to enlarge_

The preset servers list shows you any saved DNS servers that you wish to have quick access to on the main view. DNS Inspector comes with 3 default servers, which you can edit or delete.

DNS Inspector comes with the following preset servers by default:

1. Name: Cloudflare  
   Type: DNS over TLS  
   Server addresses: `1.1.1.1`, `1.0.0.1`, `2606:4700:4700::1111`, `2606:4700:4700::1001`
1. Name: Quad9  
   Type: DNS  
   Server addresses: `9.9.9.9`, `149.112.112.112`, `2620:fe::fe`, `2620:fe::9`
1. Name: Google  
   Type: DNS over HTTPS  
   Server URL: `dns.google/dns-query`  
   Server IP addresses: `8.8.8.8`, `8.8.4.4`, `2001:4860:4860::8888`, `2001:4860:4860::8844`
1. Name: DNS Inspector  
   Type: DNS over QUIC  
   Server addresses: `20.47.87.112:853`, `20.47.87.115:853`, `[2603:1030:f02:3::3fd]:853`, `[2603:1030:f02:3::430]:853`

To edit a server, tap on it from the list of preset servers. To delete a server, swipe towards the left on a server and then tap delete.

### Add or Edit a Preset Server

When editing a server, you will have to specify its name, server type, and provide information on how to contact that server which depends on its type.

#### DNS, TLS, QUIC

<img height="300" alt="A screenshot of DNS Inspector" src="https://github.com/user-attachments/assets/a5dfeff2-cc63-4c41-8f09-fe415f5acbcd" />

For DNS, TLS, and QUIC server types, you specify one or more IP addresses of the server. It's recommended that you specify at least 1 IPv4 and 1 IPv6 address.

DNS Inspector will attempt to connect to all of these addresses and return the first to provide a response.

#### HTTPS

<img height="300" alt="A screenshot of DNS Inspector" src="https://github.com/user-attachments/assets/a2ee9cb6-b925-4459-b998-14078d10de45" />

For DNS over HTTPS you must specify the URL that accepts a DNS request and provides a response. Typically, most DoH servers use `/dns-query`, but this may be different for your DoH server.

In addition, you may specify the IP addresses belonging to that server. These addresses, which some DNS clients call "bootstrap addresses", enable DNS Inspector to skip performing a DNS query to resolve your DNS over HTTPS server. To remove an entry, simply leave it blank and it will be discarded.

Lastly you may specify if HTTP/2 should be used or not. Most DNS over HTTPS servers do not require HTTP/2, however if you encounter a server that is refusing to respond to queries from DNS Inspector, you may need to enable this setting.

**Important** DNS Inspector does not support using HTTP/2 when one or more server IP addresses are specified. The ability to enable Use HTTP/2 is disabled when one or more server IP addresses are defined.
