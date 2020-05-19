# Exfiltration Tool

## Topic Definition
An exfiltration tool is a program that allows for data to be packaged and transferred from one device to another. While this can be as simple as utilizing FTP or SCP, exfiltration tools can use encryption, cryptographic techniques, and other methods to mask the outflow of data and avoid raising suspicion.

## Topic Overview
The exfiltration stage of an engagement is the moment where the attacker is able to complete their mission and extract from the organization whatever it is they may desire. Transferring the payload from the target to your device without raising suspicion is a matter of several factors including timing, methodology, size of the target, etc. I find both this particular step interesting, as well as having enjoyed several talks on cryptography. For this reason, I wanted to develop a tool that could perform data extraction using a variety of techniques, each on designed to obscure the data transfer to avoid alerting suspicion.

## Steps
Completing this goal would require a few steps.
1.) Research into existing common exfiltration methods
2.) Research into methods and techniques regarding data hiding and cryptography
3.) The implementation of this research into a tool that could transfer files using these techniques.