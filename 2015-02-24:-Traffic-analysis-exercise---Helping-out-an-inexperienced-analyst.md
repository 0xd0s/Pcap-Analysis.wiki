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
In summary host, STEPHANIE-PC, visited mpzfprxfdn.serveftp[.]com and downloaded malicious files.<br/><br/>
In order to understand what is going on in this pcap I started by looking at the statistics in Wireshark. As you can see in the below image all traffic is IPv4 with 92% of the traffic being TCP. Of the TCP traffic HTTP accounted for 76.6% of all bytes. With this information HTTP traffic seems like a good place to start. 
![image](https://user-images.githubusercontent.com/101422939/158676803-9afaba8d-3e7f-4356-b6d2-8a2fef5cd5b3.png)<br/><br/>
Filtering on HTTP we can see pretty quickly that someone visited mpzfprxfdn.serveftp[.]com with a GET request.
![image](https://user-images.githubusercontent.com/101422939/158679658-686adaac-7d87-4a26-a2b6-a7f1d26ffdfa.png)<br/><br/>
If we following the TCP stream we see a HTTP response with a content-type of "application/x-shockwave-flash"
![image](https://user-images.githubusercontent.com/101422939/158682608-f1a82f3f-85f3-4e49-a550-1336ecf03e5f.png)<br/><br/>
Lets download the some of the files to verify the file type and to run the hashes through VirusTotal. In the screen shot below you can see that several files were downloaded. I am only interested in the java-archive, pdf and x-shockwave-flash files.
![image](https://user-images.githubusercontent.com/101422939/159120162-9345d86d-5d52-4b21-90ff-7d66b24d6083.png)<br/><br/>
File information and hash can be seen below. Running the hash though VirusTotal we can see that they are heavily blacklisted.
![image](https://user-images.githubusercontent.com/101422939/159120175-d2bab32c-8572-492f-95f9-929c38ce4ff9.png)<br/><br/>
Java Archive
![image](https://user-images.githubusercontent.com/101422939/159120258-4f02e80c-9413-4130-a0da-1a1b49c157b5.png)<br/><br/>
PDF File
![image](https://user-images.githubusercontent.com/101422939/159120264-c40aa752-30e1-40a5-8f74-9b7126b2161c.png)<br/><br/>
Shockwave
![image](https://user-images.githubusercontent.com/101422939/159120278-84db9454-a42d-4651-8082-1f46aa335f83.png)<br/><br/>









