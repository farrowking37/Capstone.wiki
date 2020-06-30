![The Mind Map for the Automated Anti-Forensics Decomposition](https://github.com/farrowking37/Capstone/blob/master/topics/AntiForensics/Anti-ForensicsMindMap.png)


# Automated Anti-Forensics
## Program Function

Added to track the different functions this program could perform

### Cleanup
### Connection Manager

A "Connection Manager" program would represent one that both sets up the attackers connection as well as performing anti forensics activity programmatically throughout the engagement

## Research

This node is to track all research that needs to be completed in order to complete this project
		
### Platform

This node tracks all the various platforms/languages that I could develop for
* Powershell/Bash Scripting
* Python
* C++/C#

### OS Targeting

Added to track all tasks related with targeting operating systems

* Microsoft Windows
* Apple MacOS

This node is colored Orange to represent both my lack of knowledge and access to Apple MacOS
* Linux Kernel 4.0

### Tool Eval
This node covers researching and evaluating existing tools. Learning what their capabilities are, and trying to determine how hard it is to implement their techniques

* TimeStomp

A tool to automatically edit time metadata, especially the timestamps

* Slacker

A tool that hides files in slackspace

* CCCleaner

A tool that claims to securely delete information

* Transmorgify

A tool to automatically change file headers and footers.

## Techniques
This section is to collect any techniques that may be useful to an automated anti-forensics tool
		
### .reg File Handling
Editing the windows .reg file to remove data.
	
### Stegonography

Hiding files within other files using a variety of techniques
* Attacker File Hiding
* Exfiltration
	
### Metadata Tampering
Tampering with file metadata to make a timeline hard to construct
		
### Secure Networking
Creating a secure network connection so sent commands and the originating node cannot be seen
			
This node is colored red due to my relative lack of knowledge on the subject and the difficulty in creating a distributed environment with one tool

* Onion Routing
* Tunneling
		
### File Header Tampering
Changing or removing file headers to make information hard to read

### Layered Encryption
Using multiple layers of encryption to make it difficult to read certain files
		
### Red Herring Technique
Intentionally creating artifacts to construct a false narrative and waste investigator time/resources

This node colored orange to note the difficulty in automatically constructing a false narrative
		
### Slackspace Hiding
Hiding information within the slackspace of other files.
		
### Secure Deletion
Often involving multiple passes, deletion in such a way that file recovery is difficult.
	
## User
This node created to describe user options associated with the program
		
### Technique Selection
Allow the users to select for only a small subset of techniques to be run
		
### Technique Scripting
Allow the users to script their own techniques or methods in a similar way to NVMEs or Metasploit packages
			
This node colored red to indicate my unfamiliarity with creating a custom scripting language

# Projects
> :bulb: This section will track all projects associated with this Capstone Topic Idea

[Project 1](https://github.com/farrowking37/Capstone/projects/2) - Anti Forensics Tool Evaluation

[Project 2](https://github.com/farrowking37/Capstone/projects/3) - Data Hiding Techniques in Windows 10