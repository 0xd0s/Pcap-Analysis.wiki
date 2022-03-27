https://www.malware-traffic-analysis.net/2022/01/07/index.html

SCENARIO

LAN segment data:

    LAN segment range:  192.168.1.0/24 (192.168.1.0 through 192.168.1.255)
    Domain:  spoonwatch.net
    Domain controller:  192.168.1.9 - SPOONWATCH-DC
    LAN segment gateway:  192.168.1.1
    LAN segment broadcast address:  192.168.1.255

 
TASK

    Write an incident report based on the pcap and the alerts.

    The incident report should contains 3 sections:

        Executive Summary: State in simple, direct terms what happened (when, who, what).
        Details: Details of the victim (hostname, IP address, MAC address, Windows user account name).
        Indicators of Compromise (IOCs): IP addresses, domains and URLs associated with the infection.  SHA256 hashes if any malware binaries can be extracted from the pcap.

***

## Executive Summary
192.168.1.216 started communicating with 2.56.57.108 around 1607 on 01/07/2022. This IP delivered DLL files that were obfuscated as jgp files. Eventually data was exfiltrated from internal IP 192.168.1.216. This appears to be a variant of Arkei malware.

## Details
Hostname: DESKTOP-GXNYNO2<20><br/>
IP address: 192.168.1.216<br/>
Mac Adress: 9c:5c:8e:32:58:f9<br/>
Windows User Account Name: steve.smith<br/>
![hostInfo](https://user-images.githubusercontent.com/101422939/160183271-e3b7f4f7-acd0-4651-9afe-111a8b64d895.png)
![kerberos CNameString](https://user-images.githubusercontent.com/101422939/160183274-8cd32e7b-f1f0-4a1a-a675-d0c88f71cd24.png)

## IOCs
Malicious IP 2.56.57.108 (Arkei Variants)<br/>
 - https://www.virustotal.com/gui/ip-address/2.56.57.108/community<br/>

DLL's obfuscated as jpg files<br/>
![hashes](https://user-images.githubusercontent.com/101422939/160301353-6d3b861c-6ec6-4d87-9678-5912ccb9b171.png)
 - These are legit files. However, the fact that they are appear as jgp files is suspicious. 

Data exiltrated via zip file<br/>
![exfil](https://user-images.githubusercontent.com/101422939/160190098-a3bd7545-9092-47bd-bc50-9d9833ccccab.png)

## Investigation
Start by looking at the endpoints and sort by the largest amount of bytes. This will tell me who the talkers are and who is sending/receiving the most data.
![conversations](https://user-images.githubusercontent.com/101422939/160186121-1c75b757-f804-460c-a83e-9284e605466a.png)

We can see that 2.56.57.108 and 192.168.1.216 exchange the most data by a significant amount.We can do two things with this information.
1. Throw 2.56.57.108 into VirusTotal (VT) to see if the IP is flagged by any vendors
2. Look into the communication between 2.56.57.108 and 192.168.1.216 for anything suspicious.

As you can see below 2.56.57.108 is blacklisted by VT and associated with Arkei Variants.<br/>
![VT](https://user-images.githubusercontent.com/101422939/160186580-64838852-ec7e-41c7-a50f-bbfb70662564.png)
![VTCommunity](https://user-images.githubusercontent.com/101422939/160186584-aaa18c53-40e3-48c5-b76f-a02623f8385b.png)


I used the following link to research Arkei Variants. https://www.dshield.org/forums/diary/Arkei+Variants+From+Vidar+to+Mars+Stealer/28468/. According to this link we should expect to see obfuscated DLL files and data exfiltration 

Below you can see the DLL's being obfuscated as jpg files.
![jpeg](https://user-images.githubusercontent.com/101422939/160187115-7f1a7f83-d641-4cb3-8807-d07c721e78e9.png)
Below you can see a zip file was sent from 192.168.1.216 to 2.56.57.107
![osk](https://user-images.githubusercontent.com/101422939/160189982-21f64082-4344-48bc-9e6c-e8ff3e1821be.png)
![stream](https://user-images.githubusercontent.com/101422939/160189994-b6e1380e-2888-4149-921a-929980d928e0.png)
If we export the osk file and unzip we can see a password.txt among other files. 
![exfil](https://user-images.githubusercontent.com/101422939/160190098-a3bd7545-9092-47bd-bc50-9d9833ccccab.png)

In summary, 192.168.1.216 was infected with an Arkei malware and had data exfiltrated.

### Security Onion
In this section I am going to import the pcap into Security Onion to, hopefully, verify my findings. Below you can see the command to import the pcap and the link Security Onion provides to start investigating. 
![so-import-pcap](https://user-images.githubusercontent.com/101422939/160305749-4c9b93eb-8c7c-46f1-bb67-40affce2e6c2.png)
After following the link so-import-pcap provides I can see the Hunt page in Security Onion.
![hunt](https://user-images.githubusercontent.com/101422939/160305794-2500aeb5-62b6-4ba3-ae0d-8fc9082cdcba.png)
If we add rule.name to our search criteria we can see a rule match for "ET MALWARE Vidar/Arkei/Megumin/Oski Stealer HTTP POST Pattern." So this is indeed a variant of Arkei, specifically Oski Stealer. This verifies our findings above. 
![malware](https://user-images.githubusercontent.com/101422939/160305901-46ff8043-5b3b-4fb6-9e3e-cac0f400cd44.png)

