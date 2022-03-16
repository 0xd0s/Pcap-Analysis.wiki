[2015-02-24: Traffic analysis exercise - Helping out an inexperienced analyst](https://www.malware-traffic-analysis.net/2015/02/24/index.html)

1. Date and time of the activity<br/>
**From 201502-24 0404 to 2015-02-24 0407.**
2. IP address of the associated desktop (or laptop) computer<br/>
**10.10.100.139**
3. Host name of the associated desktop (or laptop) computer<br/>
**STEPHANIE-PC**
4. MAC address of the associated desktop (or laptop) computer<br/>
**28:92:4A:3B:5F:CD**<br/>
Screen shot for questions 2, 3 and 4.
![image](https://user-images.githubusercontent.com/101422939/158675186-fbda7b6e-8784-4bbd-a6b4-d798b6bde045.png)
5. Brief summary of the activity<br/>
In order to understand what is going on in this pcap I started by looking at the statistics in Wireshark. As you can see in the below image all traffic is IPv4 and 92% of the traffic is TCP. Of the TCP traffic HTTP accounted for 76.6% of all bytes. With this information HTTP traffic seems like a good place to start. 
![image](https://user-images.githubusercontent.com/101422939/158676803-9afaba8d-3e7f-4356-b6d2-8a2fef5cd5b3.png)
Filtering on HTTP we can see pretty quickly that someone visited mpzfprxfdn.serveftp[.]com with a GET request.
![image](https://user-images.githubusercontent.com/101422939/158679658-686adaac-7d87-4a26-a2b6-a7f1d26ffdfa.png)
If we following the TCP stream we see a HTTP response with a content-type of "application/x-shockwave-flash"
![image](https://user-images.githubusercontent.com/101422939/158682608-f1a82f3f-85f3-4e49-a550-1336ecf03e5f.png)
Lets download the file to verify the file type and to run the hashes through VirusTotal. In the below screenshot you can see that other files were downloaded from the ftp server. 
![image](https://user-images.githubusercontent.com/101422939/158683714-e6231749-95de-4f76-9fc4-3feb44851392.png)
File information and hash can be seen below. Running the hash though VirusTotal we can see that it is heavily blacklisted
![image](https://user-images.githubusercontent.com/101422939/158684191-907df995-6b15-4a28-88d9-1f5d61d41d5d.png)
![image](https://user-images.githubusercontent.com/101422939/158686110-406fb0bb-6eb9-4f09-93fb-8a0fa0249282.png)








