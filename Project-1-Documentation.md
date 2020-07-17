# Slacker Tool Evaluation
## Introduction
Slacker.exe is a tool that allows users to hide files within the slack space that is inherent to modern NTFS file systems. Slack space is unused space in a file that occurs due to the design of modern hard drives. Since most drives have set cluster sizes of about four kilobytes, any file that does not use 100% of that space will have remaining, empty space that is inaccessible using traditional file exploring software. Storing files in slackspace can be a clever avoidance technique to hide critical files while you are in the process of performing an attack. While it may have once been a more powerful anti-forensic technique, most modern forensic tools can perform slack space analysis. Slacker does use symmetric encryption measures to protect some of it’s data making this type of analysis harder.

## Installation
Installing slacker.exe is a fairly simple process. As a standalone executable, the only steps needed are to download the tool and browse to it’s directory using a command line too like PowerShell or cmd.exe. There are multiple places where this tool can be found on the internet, but I chose to download it from a repistory of forensic tools maintained on github by the user codejanus. You can find the repository containing slacker.exe at the following address: [https://github.com/codejanus/ToolSuite](https://github.com/codejanus/ToolSuite)

In order to ensure that there would be enough files on my virtual machines disk for Slacker to work properly, I first transferred over a number of pictures, documents, and music files from my own personal computer into the VM environment. I also installed several programs that would be typical on an average users PC, each of which would have created their own files on the disk.

## Using Slacker.exe

Slacker has two basic modes of operation, one for writing files to slack space and another that reads the file back out form this space and saves it to a user specified location on disk. As a command line tool, it has no user interface and must be run using a tool such as PowerShell or cmd.exe as previously mentioned.


![Fig. 1.](https://user-images.githubusercontent.com/47750499/87797465-b6363e80-c818-11ea-8783-da224b121b3f.png)
_Fig. 1. The Man Page for Slacker.exe_

The basic procedure for using slacker is to first run the command using the -s argument. This allows you to specify a file to be hidden, the root directory whose slack space you want to have the file stored, where the file storing the metadata needed to retrieve this file should be kept, a password to protect this file, as well as some options regarding how slacker should attempt to utilize the slack space that it has available. Once you have written a file using this method, you simply call slacker with the -r argument, allowing you to specify which metadata file you want to use to retrieve the data, the password associated with that file, and the location where you want the file to be saved. 
For this reason, the investigation process for this tool at this moment will be relatively short. I am still waiting to receive access to proper forensics tools from Champlain College professors, and as such cannot perform the slack space analysis that would be required to understand the difference between the various options provided. Without any ability to view the slack space there is no way for me to know what the difference between “Dumb” and “Intelligent” slack space selection looks like. I will return to this evaluation once access to those tools has been granted.
I began by choosing what file I wanted to hide. Given the limited amount of free slack space likely available on this PC, I instead decided to hide a text file containing a fake list of employees in the company who I planned to fire. I called this file “FiringList.txt”

![Fig. 2.](https://user-images.githubusercontent.com/47750499/87797516-c6e6b480-c818-11ea-8229-205449cf3bed.png)
_Fig. 2. The contents of FiringList.txt before being stored in slack space._

With the file created, the next step was to store it in the Slack Space. I created the file on the desktop so that I could attempt to store it within the slack space of the files within the Documents folder on the PC. My first attempt at performing this procedure used the command shown below, resulting in an error where slacker was unable to access files on the C:\ volume

![Fig. 3.](https://user-images.githubusercontent.com/47750499/87797543-d239e000-c818-11ea-9f7f-2fb107106830.png)
_Fig. 3. The first slacker command attempted along with the resulting error message_

After receiving this error I figured that slacker may require to have administrator permissions in order to run. I restarted my PowerShell session as an administrator, and attempted to run the same command again. I received the same error.

![Fig. 4.](https://user-images.githubusercontent.com/47750499/87797623-f7c6e980-c818-11ea-97b7-ec380e019e43.png)
_Fig. 4. The same error message displayed in an administrator powershell window_

Troubleshooting on the web mentioned that this error could occur in cases where the folders in question had been set to read only. Curious to see if that was the case, I checked the properties of both the Desktop and Documents folder to find that the “Read-Only” flag had been set to on for both folders. After toggling these off, I attempted to run the command again and again received the same error. I also attempted to run the program targeting the root C:\ folder as the target for slack space, thinking maybe there was just not enough available for the tool to work. Again, I received an error. I then considered that this may be an issue caused by the nature of VMWare’s virtual hard disk system. For this reason, I attempted to run Slacker on my own personal desktop system. I ran into the same errors there, even after setting both my desktop and documents folder to be not read only and running the command as an administrator. 
Further investigation showed that it was impossible to toggle folders to read only within Windows 10. This was likely due to some security feature within the operating system. I attempted to remediate the problem using several different trouble shooting steps, including removing the “SYSTEM” user as a folder owner, disabling Microsoft’s folder protection, and making myself the owner of the entire C:\ drive to no avail. It seems likely that some step this tool performs has since been flagged as suspicious activity and is blocked by Microsoft in it’s most recent operating system. Further analysis is required.

## Conclusions
While Slacker seems like it would be an interesting and useful tool, I was unable to get a working build of it to run either in my virtual windows 10 environment or on my live desktop PC. For this reason I will have to label it as impossible to complete for now until I can get access to a wider range of operating systems to test the tool on.


# TimeStomp Evaluation

## Introduction
TimeStomp is a piece of anti-forensics software that is designed to edit the MACE (Modified-Accessed-Created-Entry) attributes of a file. These attributes, if left intact, can aid a forensic investigator in putting together a timeline for events on a computer. By carefully taking note of when suspicious files were created, where, and by whom, they might be able to determine how the breach occurred. If, however, we modify all these timestamps to read the same value, or to read completely random values the process of creating the timeline will be much more complex. This will slow down the rate of investigation, making it more time intensive, and therefore expensive, to complete an investigation of the case. 

## Installing TimeStomp
My first step in installing TimeStomp was finding a website where it was available to be downloaded. Thankfully, former LCDI head Jon Rajewski has a copy of the tool available to download on his blog. You can find it, and other forensic resources, available at [https://www.jonrajewski.com/resources/](https://www.jonrajewski.com/resources/)
To download the tool, I simply clicked on the  “TimeStomp.exe” link under the “Anti-Forensic Tools” section of the page. When prompted by windows, I opted to save the file. Doing this placed the “timestomp.exe” program into my windows downloads folder. Attempting to running this executable gave me the windows notice that “This app can’t run on your PC”

![image](https://user-images.githubusercontent.com/47750499/87797994-70c64100-c819-11ea-8219-a58c95c72aa0.png)
_Fig 1. The Windows Error Message_

This error led me to seek out another sort of the program. I found a github repository of various cybersecurity tools maintained by the user codejanus. You can find the repository here: [https://github.com/codejanus/ToolSuite](https://github.com/codejanus/ToolSuite)
This repository contained a copy of timestomp that I attempted to download. While this version of the program did seem to run, it was also immediately detected by Windows Defender which detected it as a virus. I disabled Windows Defender following the steps underlined in the “Disabling Windows Defender” section.
After disabling Windows Defender, I redownloaded TimeStomp and attempted to run it both by trying to launch it as an application, as well as trying to call it at the powershell command line. Unfortunately, neither method worked, both displaying the same “This executable is not a valid application for this OS” error. For this reason, I was forced to seek out an alternative application that did work for Windows 10.
 
![Fig. 2.](https://user-images.githubusercontent.com/47750499/87798079-8d627900-c819-11ea-8603-a7857fbaf791.png)
_Fig. 2. The same Error Message as it appears in Powershell._


## Disabling Windows Defender
In order to complete the installation process for TimeStomp.exe, I was required to disable Windows Defender, which analyzed and detected the program as a virus. To do this, I took the following steps.
1. I launched Windows Defender and received the following view.

![Fig. 3.](https://user-images.githubusercontent.com/47750499/87798169-abc87480-c819-11ea-8cd8-7b684d9c8042.png)
_Fig 3. The Windows Defender Main Window_

2. I clicked the settings button visible in the upper right-hand corner in the above screenshot
3. In the windows setting menu that was created, I disabled Real-time protection. This would keep Windows Defender from actively trying to scan my PC while it was in use.

![Fig. 4.](https://user-images.githubusercontent.com/47750499/87798236-bd118100-c819-11ea-8945-9167f91b4667.png)
Fig 4. The Modified Windows Defender Setting

With these steps completed, Windows Defender is disabled for long enough for the evaluation to be completed.

## Conclusions
While timestomp is one of the most referenced pieces of anti-forensics softwar, it does not appear to run on a basic Windows 10 installation. Windows 10 is an incredibly common operating system to find in modern enterprise environments as well as in home user use. If it is unable to affect these machines, the tool is unfortunately not worth considering. 
However, timestomp is just one tool that can perform this type of technique. I will instead be analyzing other tools that should be able to edit the MACE values of files on Windows 10 systems.

# TimeStomper Tool Evaluation
## Introduction
TimeStomper is a proof of concept tool that uses the Windows SetFileTime() API to modify the MACE (Modified-Accessed-Created-Entry) values of files. This technique is commonly called timestomping, named after TimeStomp, an executable that popularized the technique. However, TimeStomp no longer runs on Windows 10, so I am turning to a more up to date alternative tool.

## Installation
TimeStomper is a publicly available PoC program created by the github user slyd0g. You can find it at this link: [https://github.com/slyd0g/TimeStomper](https://github.com/slyd0g/TimeStomper)
From this github page, brose into the release folder. There you’ll find the three files needed to run TimeStomper. I downloaded a copy of each and placed them within a folder named “TimeStomper” to ensure they would stay grouped together should I need to move this tool’s location.
 
![Fig. 1.](https://user-images.githubusercontent.com/47750499/87798471-124d9280-c81a-11ea-8ac0-2d02227a9d47.png)
_Fig 1. The contents of my TimeStomper directory_

With these files downloaded, TimeStomper was ready to be used.

## Using TimeStomper
Note: I was unable to get this tool working on my SEC335 VM. However, it ran just fine on my host Windows 10 device. Some file paths may have changed as a result.
Using Timestomper is simple. It is a command line only tool with only 8 possible arguments, as shown in this screenshot of its help page.
 
![Fig. 2.](https://user-images.githubusercontent.com/47750499/87798568-2e513400-c81a-11ea-887f-b80a2949e4f6.png)
_Fig 2.  The TimeStomper help page_

To explore TimeStomper’s settings, I created a test file, as well as a test directory to explore its functionality. The structure of these files and directory are shown here.
 
![Fig. 3.](https://user-images.githubusercontent.com/47750499/87798604-38733280-c81a-11ea-8654-6779668b7d3a.png)
_Fig 3. The contents of the TestFolder directory._

The first thing I tested was randomly setting all MACE values for the “Test1.txt” file. To do this, I used the -z r argument. You can see the full command and the result in the screenshot below.

![Fig. 4.](https://user-images.githubusercontent.com/47750499/87798676-4c1e9900-c81a-11ea-8170-9e31d39a033d.png)
Fig 4. The results of randomly setting all MACE attributes as viewed through the command line

As you can see in the above screenshot the date and time that the file were edited do not appear in the command line. However, if you view the file properties using the Windows GUI you can see what the values were changed to.

![Fig. 5.](https://user-images.githubusercontent.com/47750499/87798715-5771c480-c81a-11ea-8edd-ea23eaebca75.png)
_Fig 5. The MACE data as viewed through the Windows GUI_

I believe that the reason these values are not able to be displayed within the windows CLI is that they are simply too far outside the expected range of dates. Having repeated this command several times the random function always seems to generate dates with these types of ranges. While this would be useful to tamper with timeline analysis, it is an incredibly obvious technique. 
The next technique I tried was manually setting the date and time for a folder. In order to test this, I decided that I would make the “SecondFolder” directory appear as if I had created it one day earlier. 

![Fig. 6.](https://user-images.githubusercontent.com/47750499/87798759-66587700-c81a-11ea-891d-02384cb5cabe.png)
_Fig. 6. The Created time of the SecondFolder directory before TimeStomper_

Again, I used the -z flag, this time specifying the date and time that I wished to be used. The full command as well as the results can be found below.

![Fig. 7.](https://user-images.githubusercontent.com/47750499/87798822-7b350a80-c81a-11ea-8440-31bb84212d65.png)
_Fig 7. The Results of running TimeStomper targeting a folder using a specific Date and Time._

As you can see while the program was successful in editing the date and time of the file to be exactly one day earlier, TimeStomper also recursively changed the date and time of all the files contained with in SecondFolder. However, when I tried the same process on the main TestFolder directory itself, it only performed the edits one layer deep. In other words, when TimeStomper targets a directory it by default will always change the MACE values for all contained files and subdirectories but will not change values for any files or subdirectories within its own subdirectories. This manual setting of a files MACE data could be useful for a variety of tasks. For example, hiding a shell in System32 could become easier, as you could change the MACE information of your backdoor to match the information of other files in that folder. To an unsuspecting user, it may appear as if the file belongs there.

![Fig. 8.](https://user-images.githubusercontent.com/47750499/87798898-90aa3480-c81a-11ea-85b8-16033f2c1cd9.png)
_Fig 8. The Results of running TimeStomper targeting a directory containing subdirectories._

The final functionality left to test was TimeStomper’s ability to edit the MACE data of one file to be the same as the MACE data of another. To perform this, I decided to create a new file, Test3.txt, and set the value of Test1.txt’s MACE information to the value of Test3’s.
I first created Test3.txt simply by right clicking and using the “New > Text File” dialog prompt within windows. I also then manually edited the contents of the file to update the modified and accessed values of the file. I then used the -p2 option in TimeStomper to specify Test3.txt as the basic template for the copy procedure.

![Fig. 9.](https://user-images.githubusercontent.com/47750499/87798976-a586c800-c81a-11ea-9493-af0530a03c0a.png)
_Fig 9. The results of using the -p2 argument in TimeStomper_

The command worked as expected, and the values of both Test3.txt and Test1.txt were set identical. This could be an incredibly useful tactic for someone performing an offensive security investigation. For example, if a configuration file needed to be changed to allow the attacker to perform some basic command, they could first set the value of any other file on the system to the MACE data of the target file. Then, after changing the file, simply copy back the correct MACE data so there would be no suspicious write behavior apparent in it. This would only take two TimeStomper commands.

## Conclusions
TimeStomper is a powerful tool that gives attackers all the options that they need in order to make timelines hard to construct. While I have found that it’s random time generation function is simply too obvious to an investigator, the fact that it allows users to manually set each property, as well as to copy values from other files on the system gives it flexibility and real world applicability. It also does not require escalated privileges to run, a big help when you are making the initial entry to a system. Overall, it is an incredibly useful replacement to TimeStomp, and should be something that any forensics investigator is aware of. 


# Transmogrify Tool Analysis
## Introduction

Transmogrify is a tool packaged as a part of MAFIA, the Metasploit Anti-Forensics Investigation Arsenal. It was released alongside other powerful tools like TimeStomp, Slacker, and SAM Juicer two of which I have analyzed as well. The intent of Transmogrify is to automatically find and alter the file signatures and trailers to the signature and trailer of another type of file. The file signature and trailer is used by operating systems such as Windows to determine where the file begins and ends on disk, as well as to determine the type of file. Altering these values can be useful if you are storing files within slack space, as the changed signatures will make automatic file scrapers more likely to pass over your file, or to make it seem as if the file failed to completely recover. However, should the attacker need the file they can simply run transmogrify again to replace the signatures to their original value, restoring the function of the file.

## Installation
Normally this is where I would discuss the process of tool installation, describing the steps that I went through to find the tool in question. However, while I can find plenty of documented evidence that this tool was at one time released, any presence of it on the internet appears to have disappeared. 
Searching for “Transmogrify Tool” on Google provides links to a tool with the same name that performs Java code analysis and refactoring, a completely different function than the file manipulation.  

![Fig. 1.](https://user-images.githubusercontent.com/47750499/87799260-02827e00-c81b-11ea-984a-575c4a66580d.png)
_Fig. 1. A google search for Transmogrify tool_


Further refining this google search by including the phrase “Anti-Forensics provides a number of references to it in various web sources. From forum posts to published scientific journals, it is frequently mentioned as a member of the MAFIA suite of tools but there are no remaining active download links to it on any source.
 
![Fig. 2.](https://user-images.githubusercontent.com/47750499/87799299-0ca47c80-c81b-11ea-8f98-395f772f7a15.png)
_Fig. 2. A google search for Transmogrify Anti Forensic tool_

With both of these leads having come up empty, I figured that I may be able to find the tool in the same github repository that I had found both Slacker and TimeStomp in, reasoning that if they hosed copies of those two tools the maintainer may have included a copy of Transmogrify as well. I returned to codejanus’ github repository, and searched it for any mention of the word Transmogrify and again found no results.

![Fig. 3.](https://user-images.githubusercontent.com/47750499/87799344-162de480-c81b-11ea-8740-7f26ca466c4e.png)
_Fig. 3. The result of searching codejanus’ ToolSuite repo for Transmogrify_

It was at this point that I found a forum post on forensicfocus.com, a site that describes itself as a forum for digital forensics and E-Discovery professionals. Here a user going by the name of AT87 reached out asking if any of the users there had been able to find the tool, but the responder could not find a source for this tool either. You can find this forum post by clicking through [here](https://www.forensicfocus.com/forums/education-and-training/mafias-transmogrify/).
It is for these reasons that I believe that Transmogrify may have never existed as a tool, and rather exists as a technique documented by the Metasploit team. While the other tools in the MAFIA tool kit were eventually released and have at least some presence online, the fact that this tool only appears in research articles and not in any related repository or search would be strange had the tool actually been effective.
However, though the tool cannot be found, this is a fairly easy process to complete manually. To demonstrate this, I will be performing a manual “transmogrification” on an executable on my computer, disguising it as a .JPG file. 

## Performing a Manual Transmogrification
To perform this attack manually we will need access to a program that allows us to directly edit the hex values of a given file. For this demonstration I will be using 010 editor, as it has a free 30-day trial, is available on all operating systems, and I am familiar with using it in my schoolwork. Using another utility such as HxD would work just as well though some of the basic steps for opening and editing a file may not match. 
I began this process by downloading and installing 010 Editor, accepting all the defaults in the installation process. 010 Editor and it’s free trial can be downloaded for any platform by going to the address linked [here](https://www.sweetscape.com/download/010editor/). With the tool installed, all that was left to do was to download a target.exe to hide and change the file signature and trailer values to demonstrate a simple proof of concept for the technique. Once the program had completed its installation, I was greeted with this splash screen.

![Fig. 4.](https://user-images.githubusercontent.com/47750499/87799859-b97ef980-c81b-11ea-818d-428919fc0e06.png)
_Fig. 4. The appearance of 010 Editor following installation._


I decided to use PuTTY as my test .exe file. PuTTY is a Windows application that can perform SSH and Telnet login sessions to allow for remote login to any system that supports those protocols. It would be a useful program to bring into an environment if you were looking to spread in the internal network, and is easy to download. PuTTY can be downloaded by clicking the link here and selecting the appropriate version. For this demonstration I will be using the 64-bit binary version of the program.
With putty.exe in my downloads folder and 010 Editor open I could simply open putty.exe by browsing to its location in the File > Open menu. When prompted, I installed a package that would automatically perform context highlighting for the Portable Executable file format. The first four hex characters of any standard PE file are 4D 5A or the characters “MZ”. To disguise the identity of this file, we would first have to remove this signature and replace it with the appropriate file signature of the JPEG file format. We will also need to add a trailer to this file as otherwise it will be obvious that it was modified in some way. 

![Fig. 5.](https://user-images.githubusercontent.com/47750499/87799900-c996d900-c81b-11ea-81a4-2f4c0d02a650.png)
_Fig. 5. The PE file signature as it appears in 010 editor._

As the JPEG’s format’s file signature is 8 hex characters long, we need to commit the sequence 4D 5A 78 00 to memory. These are the hex values that we are over writing, and they would need to be restored in order for the file to work properly. Once we have these values stored off, we simply replace them by typing in the desired characters into 010 editor.

![Fig. 6.](https://user-images.githubusercontent.com/47750499/87799944-d7e4f500-c81b-11ea-9793-cfa9d9417a4d.png)
_Fig. 6. The new file header._

To add the trailer and complete the conversation, we simple need to scroll to the bottom of the hex, select the last character of hex that had been in the file, and append the JPEG standard’s file trailer.

![Fig. 7.](https://user-images.githubusercontent.com/47750499/87799994-e3382080-c81b-11ea-85ff-972c643adddc.png)
_Fig. 7. The JPEG file trailer appended to putty.exe_

With these modifications complete, we can simply save the file again as “putty.jpg” using the File > Save menu. This will create a new file on disk containing the code of Putty that appears as a jpeg.

## Conclusions
While this technique can be useful for hiding programs in slack space, performing this task manually in a way that would be convincing to a forensic analyst would be tricky. AS you may have noticed in figure 6 parts of the binary still mention that “This file cannot be run in DOS mode” a warning that would never appear in a .jpg file and almost always appears in a PE file. This combined with the fact that just changing the file headers does not make the content of the file a valid .jpg means that it will be unable to open in windows. This technique is best reserved for one or two high importance files that may end up fractured across multiple file’s slack space or stored in a hard to find place within the file structure. It does make it harder for someone to determine what the purpose of the file is without specialized tool, but without a deep understanding of both the original file structure and the new file structure your results likely will not stand up to intense scrutiny. 

# CCleaner Tool Evaluation
## Introduction
CCleaner is a tool published by Piriform Ltd. It is one of several tools that they have released aimed at the average desktop consumer. Along with CCleaner they have released Defraggler, a hard drive defragging utility, Speccy, to analyze a computer’s hardware components and Recuva, a consumer grade file recovery tool. CCleaner claims to improve the privacy and efficiency of a windows PC by deleting browser artifacts, automatically deleting and modifying settings to improve efficiency, and giving people the ability to limit what programs boot on startup. It is its ability to remove browser artifacts automatically that I am the most interested in. In many forensic investigations, browser artifacts can be some of the most important components of the case. Seeing what sites have been visited, when they were visited, and other key information about the user’s browsing history can aid researchers in constructing a timeline. If CCleaner is able to significantly disrupt the number of artifacts that can be found after it has been run, that would make it a tool worth considering in the anti-forensics arsenal.

## Methodology
As I am attempting to examine the efficacy of this tool rather than the mere operating procedure as I had been for the other tools in this evaluation. I will be copying the methodology used in a Magnet Forensics test of the tool. You can find this analysis, and their results, by clicking [here](https://www.magnetforensics.com/resources/oh-no-the-suspect-ran-ccleaner-to-get-rid-of-the-evidence/).
The basics are as follows. I installed CCleaner by browsing to its download page which you can visit by clicking [here](https://www.ccleaner.com/ccleaner). I followed all the default installation steps, excepting I did not also install Google Chrome as I would be performing most of my web browsing on Firefox. With the tool downloaded and installed, I generated some web history by browsing to some common popular websites, as well as making use of “theuselessweb.com” to rapidly fill my web history with a variety of different pages. I have also downloaded and installed Nirsoft’s BrowsingHistoryView. BrowsingHistoryView is a great, free forensic tool that I have used as a part of my classes at Champlain College to examine web history. I will run it on my system and document the results to see how many artifacts exist as a control. I will then run CCleaner, restart the Virtual Machine, and again run BrowsingHistoryView and compare the results.

## The Control Examination
To begin this process, I ran a control examination of the browser history using BrowsingHistoryView. I began by launching the application, which immediately displayed a “Advanced Options” dialog prompt upon launching. This allowed me to specify whether I was targeting specific URLs, what the time-frame of the investigation was, and what browsers I wanted to have history pulled from. As per the methodology outlined in Magnet Forensics own experiment, I left all these settings to their default value, which you can view in figure one.

![Fig. 1.](https://user-images.githubusercontent.com/47750499/87800544-8721cc00-c81c-11ea-9091-08aac97c7d35.png)
_Fig. 1. Default Settings For BrowsingHistoryView_

I simply closed this window to confirm my settings. I was then presented with the main window of BrowsingHistoryView, devoid of any results. I then ran the tool for the first time by clicking the “Refresh” button located in the upper left-hand corner of the tool and highlighted in figure 2. This automatically captured all the web artifacts the tool was able to find, which came out to 200 items in total. This represented a capturing of all the web traffic that I had generated for my browser as part of the test.

![Fig. 2.](https://user-images.githubusercontent.com/47750499/87800624-9a349c00-c81c-11ea-8c1e-cd7995e92ae4.png)
_Fig. 2. BrowsingHistoryView’s state after the control run._

## Running CCleaner
After capturing this baseline measure of the computer’s browsing artifacts the next step in the methodology was to launch CCleaner and run it to remove any browser artifacts using the default settings. Upon launching CCleaner I was prompted to “Take my PC Health Check.” This function appears to have replaced the “Easy Clean” setting, and I closed out of this offer so I could run the scan I desired manually.

![Fig. 3.](https://user-images.githubusercontent.com/47750499/87800664-acaed580-c81c-11ea-8a0d-9af68e5fc041.png)
_Fig. 3. The CCleaner Free PC Health Check Prompt_

After closing this menu I was presented with the CCleaner interface, which provided me with the Health Check option, as well as the option to run a Custom Clean, alter my registry, access other packaged tools, as well as to view the options or upgrade the program. At this point seeing that Health Check appeared to be the standard scan option, I decided to run it and see how it altered my browser history. In order to perform this scan, CCleaner required me to close my open firefox window, something not required by BrowsingHistoryView 

![Fig. 4.](https://user-images.githubusercontent.com/47750499/87800700-b6383d80-c81c-11ea-8f4d-07e451678c76.png)
_Fig. 4. The Prompt to Close Mozilla Firefox created by CCleaner_

After clicking the “Close and Analyze” button I waited a few moments for the scan to run, and then was presented with the following screen summarizing the problems that CCleaner had found on my system. I clicked the “Make it better” button here to resolve these issues without customizing any settings, following the methodology outlined in the Magnet Forensics report. 

![Fig. 5.](https://user-images.githubusercontent.com/47750499/87800738-c223ff80-c81c-11ea-9e82-f0037459f37b.png)
_Fig. 5. The CCleaner Summary Screen._

After running this scan I was notified that the junk had been removed, and the trackers had been deleted from my PC. I then restarted the computer as per the methodology and performed my second capture of the browser history.

## The Experimental Examination
After running CCleaner, I then performed another examination using BrowserHistoryViewer to determine whether any artifacts on the machine had been deleted. After opening the program, closing the advanced settings window, and clicking the refresh button as I had done in the control examination, the result only 5 events in the history. Three were created by the program Discord, which I had installed on the test machine in order to better simulate an average user’s computer. The other two were the firefox welcome page, which were created when I launched FireFox. In short, CCleaner had completely wiped the browser history, or at least all traces of it that BrowserHistoryViewer were able to find. 

![Fig. 6.](https://user-images.githubusercontent.com/47750499/87800827-e54eaf00-c81c-11ea-8527-5fedb49c14bd.png)
Fig. 6. BrowsingHistoryView’s state after the Experimental Run

This result surprised me, as CCleaner had not succeeded in removing a significant number of artifacts in Magnet Forensics tests. For this reason, I decided to examine FireFox’s cookies.sqlite file to see how many cookies had remained following the cleaning. I downloaded the program “DB Browser for SQLite” to provide a human readable view of the SQLite file that was used to store the cookies. There were 47 cookies in tact, though a number of these were mozilla cookies that could have been created as a part of the download and installation process of SQLite. Cookies associated with twitter.com, ccleaner.com, and google.com all remained, however.


![Fig. 7.1.](https://user-images.githubusercontent.com/47750499/87800863-f13a7100-c81c-11ea-86e0-bfecc7a26f0d.png)
_Fig. 7.1. Some of the cookies preserved by CCleaner._

![Fig. 7.2.](https://user-images.githubusercontent.com/47750499/87800893-f8fa1580-c81c-11ea-8eff-452ccd5e7232.png)\
_Fig 7.2. Some of the cookies preserved by CCleaner_

## Conclusions
The results of my own examination run contrary to the results found by Magnet Forensics. While in my examination CCleaner deleted 100% of the browsing history viewable by tools and a majority of the cookies, in Magnet Forensic’s examination there was a reduction on only some areas, with a majority of the artifacts still present to be viewed. I believe that there are a few reasons for this. Firstly, Magnet Forensic’s investigation is older, testing CCleaner v4.02.4115 as opposed to the most recent version of 5.67.7763. It may be that it has since been updated to provide improved performance. Secondly, Magnet Forensic used their own, professional grade examination software to find browser artifacts. This tool may have been able to scrape these results from deleted files on disk, something that BrowserHistoryView is unable to do. If I had the same software, I may have seen similar results.
Overall, it appears that the current version of CCleaner does an admirable job of deleting browser artifacts available using free tools available online. However, the Magnet Forensics study casts doubt that it would be able to perform on a professional level.


