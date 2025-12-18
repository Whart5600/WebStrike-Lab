# WebStrike-Lab
I Analyzed network traffic using Wireshark to investigate a web server compromise, identify web shell deployment, reverse shell communication, and data exfiltration.

Q1: Understanding the geographical origin of the attack aids in geo-blocking measures and threat intelligence analysis. What city did the attack originate from?

<img width="720" height="420" alt="image" src="https://github.com/user-attachments/assets/901a7768-79d0-4385-a04e-75debe8f37a7" />

<img width="335" height="103" alt="image" src="https://github.com/user-attachments/assets/e79b09d5-6004-4451-b841-ef4a6dfddab1" />


After taking a look at pcap file, There are only 2 IP addresses were captured. Which 117.11.88.124 is probably the client (attacker) and 24.49.63.79 is a web server

<img width="720" height="232" alt="image" src="https://github.com/user-attachments/assets/06763bbb-63b0-4891-a3b9-e9b1faf2eae3" />


<img width="720" height="211" alt="image" src="https://github.com/user-attachments/assets/c65f0aab-1f1d-4e28-991d-86f27d3599f4" />


I used iplocation to find both of IP addresses, attack was from the China and the web server was on the US

Q2: Knowing the attacker’s user-agent assists in creating robust filtering rules. What’s the attacker’s user agent?

<img width="720" height="286" alt="image" src="https://github.com/user-attachments/assets/4273a8e7-df28-4681-a05c-11efec433566" />


Follow HTTP or TCP stream of HTTP traffic, here is the user-agent of the attacker

Q3: We need to identify if there were potential vulnerabilities exploited. What’s the name of the malicious web shell uploaded?

<img width="720" height="612" alt="image" src="https://github.com/user-attachments/assets/68ec76ed-f860-45c9-af81-caf487d44d68" />


After browsing the website, the attacker found the upload page and used POST method to upload php reverse shell to the server which was a successful attempt.

Q4: Knowing the directory where files uploaded are stored is important for reinforcing defenses against unauthorized access. Which directory is used by the website to store the uploaded files?

<img width="720" height="559" alt="image" src="https://github.com/user-attachments/assets/e3ece1b2-6183-4344-a6b2-6afdf94a4cb9" />


The php reverse shell was uploaded to this directory which will be rendered inside table

Q5: Identifying the port utilized by the web shell helps improve firewall configurations for blocking unauthorized outbound traffic. What port was used by the malicious web shell?

Look at the content of php reverse shell, The port that was used is 8080

<img width="720" height="155" alt="image" src="https://github.com/user-attachments/assets/6484290f-1c31-436c-bd3a-381ebad66014" />


Which the attacker successfully gained the reverse shell from the server.

Q6: Understanding the value of compromised data assists in prioritizing incident response actions. What file was the attacker trying to exfiltrate?

<img width="717" height="653" alt="image" src="https://github.com/user-attachments/assets/7c7c295e-0023-4010-aaca-ccd8f53fd738" />

