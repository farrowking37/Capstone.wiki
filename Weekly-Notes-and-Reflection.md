> :bulb: This is a weekly, running narrative describing the progress that I have made on my Capstone

# Week of June 15th
This week I completed my first project, evaluating 4 different tools that could be used for anti-forensics purposes. Among these, the most successful tool was CCleaner, very surprising considering other professional level analysis found that it was overall unsuccessful at destroying browser artifacts. 

I was also able to get an updated version of Timestomp called Timestomper running in Windows 10 to modify MAC data, and discovered that Slacker no longer supports Windows 10, and a tool often referenced called "Transmogrify" appeared to have never been released. 

# Week of June 22nd
This week was rather slow. Due to outside obligations to work, job hunting, and family, I was unable to put in a lot of development into my capstone this week. However, I did do a lot of thinking about where the next step in my project would be. Having found the concept of data hiding to be interesting, and having received information and resources on several data hiding techniques from other professors at Champlain, I decided that my next project would be devoted to creating a proof of concept for various data hiding techniques. 

My intent is to code these in python, or to perform them manually, but other5 programming languages or methods will be explored.  

# Week of June 29th

This week I was able to make much more progress on my project. I started by researching a few different data hiding techniques that were viable on windows. The four most promising techniques that I had found were using steganography, particularly least significant bit steganography, NTFS alternative data streams, hiding data in the MBR or GPT, and manipulating the .zip file format to hide files within it. I performed a manual proof of concept for the first two techniques, and I am working on trying to demonstrate at least manipulating the .zip file format by hand before I try to find a tool that can perform this technique.

# Week of July 6th

This week was slower. Due to a combination of the holiday weekend as well as additional pressure from work I was only able to complete the evaluation of various data hiding techniques by documenting data hiding in .zip folders. I also intended to discuss some of the consequences of this project, but could not find many good academic sources discussing the benefits and costs of public disclosure of vulnerabilities/techniques. 

# Week of July 13th
This week I completed the proof of concept that I had intended to create as the end result of this project. Looking at the various data hiding techniques that I had explored, I figured one of the simplest to design and implement would be a cipher. I created a cipher of my own design that generates a translation dictionary for the majority of the standard ASCII character set. Each character in the message is translated into one of the words in the list, chosen at random from all possible words. This improves the cipher's resistance to frequency analysis. Expanding this proof of concept is where I hope I continue to develop this project going forward.

# Week of July 20th
This week was spent handling some administrative tasks for this project. I transferred my documentation of Project 1 into the github wiki, and wrote new textual documentation for my technique analysis in Project 2. In following weeks I will be working on making my proof of concept cipher operate on the actual bytecode of files rather than on only ASCII text. This would make it more of a data hiding tool, bringing it closer to an encryption technique. 

# Week of July 27th
This week was spent improving the quality of the documentation of this project. I transferred more of my documentation and written work for this project into this wiki. In addition, I recorded a ten minute discussion of my proof of concept program. This demonstrations covers the usage of the program, as well as the theory behind it, the techniques used to create it, and the next steps that I would like to take in development.

# Week of August 3rd
This week was spent creating some more formal documentation as part of the completion of this first capstone stage. I did another problem analysis, this time looking at the project from an ethical perspective. I also completed an Abstract, Problem, and Purpose statement for this project, which you can find in the "Automated Anti-Forensics" topic idea listed under the Documentation header.

# Week of September 7th
After taking some time off from this project to enjoy what was left of my summer break and to settle back into classes I have now returned to actively working on this project. My POC code, now called Ishmael, can now encode any given file into a string generated through the use of a wordlist. I will also be spending time this week more formally documenting some of the background behind my project.

# Week of September 14th
This week was spent revising my historical background documentation. Adding a summary of the history of encryption, as well as discussing the difference between encryption and steganograpy. Additionally, I revised my initial description of the history of steganography to remove any references to early encryption techniques.

# Week of September 23rd
This week was spent preparing myself to perform a performance analysis on Ishmael. I knew what I wanted to measure, namely the overall runtime and the effects that various word lists could have on a program. However, to perform this I knew that I would be recording a lot of data, and I wanted to make sure that any data set I captured would be enough to draw some conclusions. I also had to update the current code for Ishmael to add a timer that recorded the overall encryption time. 

# Week of September 30th
This week I actually performed the performance analysis. While I had investigated automating this process I ultimately decided that the time I would spend more time getting automation working. Overall, there were very few issues with running this test. The only significant issue that I had were due to an error in code structure that could cause a fatal memory leak error. With that issue exposed, and some more data in hand, I believe the program should overall perform much better in future. 