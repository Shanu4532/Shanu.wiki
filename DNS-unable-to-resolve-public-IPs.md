# DNS


1. ## Issue 
        As reported by Client, the DNS server was unable to resolve public IP's.

2. ## Detailed Description 
        Client described problem as follows
*       DNS was working fine on local network, i.e. while accessing local pages DNS gave desired result.
*       Where as, when tried to access internet or any public IP DNS failed to do so.
*       Client reported that, this issue started from morning. 

3. ## Setup Details
        Details of the setup are as follows:
*       Client has DNS server installed on the LINUX machine.
*       Server is setup to listen on port 53.
*       Sever will accept resolve query from any IP address including localhost, 192.168.2.0/24 and 172.16.0.0/16.
*       All the zones and master slaves are defined, and forwarders are set.

4. ## Logs
       Log has been collected from client for further study of the issue:
1. 	Oct 14 03:28:03 ocs named[752]:   validating @0xb3088890: . SOA: got insecure response; parent indicates it should 
        be secure
*         It seems that this problem is related to new DNSSEC feature which is by default enabled. And it causes forwarders 
        to be authenticated and DNS forwarder we are using does not support DNSSEC.
*         This is concluded from this link : https://stackoverflow.com/questions/13342003/ns-got-insecure-response-parent- 
        indicates-it-should-be-secure
2. 	ocs named[752]: error (unexpected RCODE REFUSED) resolving 'gvt0.com/A/IN': 216.239.34.10#53
*       It seems that some spammer is hitting the server with bogus RBL
*       It is referred from: https://www.knownhost.com/forums/threads/unexpected-rcode-refused-named-going-nuts-because-of-spam.4317/
3. 	Oct 14 03:30:55 ocs dhcpd: DHCPDISCOVER from 9c:3d:cf:be:23:19 via eth1: network 10.0.0.0/8: no free leases
*       It means that a device on the network is asking for an IP address, but server doesn't know about it.
*       It is referred from: https://lists.sdsc.edu/pipermail/npaci-rocks-discussion/2016-November.txt
4. 	ocs named[752]: error (no valid DS) resolving 'a151.g.akamai.net/ANY/IN': 8.8.8.8#53
*       This line also refers to the DNSSEC in named.conf file which is set to auto we have to set it to no.
*       It is referred from: https://serverfault.com/questions/413600/bind-9-7-3-not-forwarding-to-isp-dns-server-only-local-resolving-successful
5. 	ocs named[752]: error (broken trust chain) resolving 'fs.microsoft.com/A/IN': 4.2.2.2#53
*       This line also refers to the DNSSEC in named.conf file which is set to dnssec-enable yes we have to set it to no.
*       It is referred from: http://pewetheb.blogspot.com/2013/11/named-error-broken-trust-chain.html and https://www.centos.org/forums/viewtopic.php?t=49614
6. 	ocs named[752]: error (no valid KEY) resolving './DNSKEY/IN': 192.228.79.201#53
*       It Means that the system date is wrong once you correct the system date this error should no longer exist.
*       It is referred from: https://forums.fedoraforum.org/showthread.php?265257-named-error-(no-valid-KEY)-resolving-DNSKEY-IN
7. 	ocs named[752]: validating @0xb2396170: org DS: no valid signature found
*       This line also refers to the DNSSEC in named.conf file which is set to dnssec-enable yes we have to set it to no.
*       It is referred from: http://badlywired.com/2014/11/no-valid-signature-found-bind-dns-log-error-centos/

5. ## Problem Identification

        Following problems are predicted which seems to be the main cause of the error:
* DNSSEC: whole DNSSEC block is causing problem as its predicted that the forwarders does not have the same DNSSEC block configuration.
* 	System time must be incorrect, once we change the system time there should be no more errors.
* 	There may be some spammer who might be sending bogus hits on the server.
* 	There may be an unknown system requesting an query.
