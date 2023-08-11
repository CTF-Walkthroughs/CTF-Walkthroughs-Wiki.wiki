# Jurassic Park Write-up
![Screenshot from 2023-08-11 16-12-35](https://github.com/CTF-Walkthroughs/CTF-Walkthroughs-Wiki/assets/97861439/46743e17-6b56-4285-9a0c-4b465b64fa3a)

This is the writeup for the Jurassic Park CTF on TryHackMe!
https://tryhackme.com/room/jurassicpark

[![Screenshot)](https://www.youtube.com/)

tags: sqli, dinosaurs, linux


## **ENUMERATION**

First let's kick things off with some classic nmap scans to get a lay of the land.

export IP=10.10.82.128
`nmap -F $IP`
     
Starting Nmap 7.94 ( https://nmap.org ) at 2023-08-11
 15:01 EDT
Nmap scan report for 10.10.82.128
Host is up (0.20s latency).
Not shown: 98 closed tcp ports (reset)
PORT   STATE SERVICE
22/tcp open  ssh
80/tcp open  http

Nmap done: 1 IP address (1 host up) scanned in 1.22 s
econds


Next, we'll start another scan in the background to check the higher ports.


### WALKING THE WEBSITE

We find the following message.


## **ENUMERATING SSH**

## **LOCAL ENUMERATION AND EXPLOITATION**

Checking `sudo -l` shows a curious permission.


## **PRIVESC**

Thanks for reading!
