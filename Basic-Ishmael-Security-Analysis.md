# Abstract
The goal of this analysis was to analyze the Ishmael encryption scheme’s ability to defend against the common cryptoanalysis methods of brute force and frequency analysis. While the encryption scheme was designed to be resistant to this type of attack, this analysis represents the first analysis of the efficacy of the design. This analysis will cover the various methods attempted and discuss the findings from each.

# The Efficacy of Brute Force Attacks against Ishmael

The first technique that I examined was the possibility of brute forcing the encryption scheme. If such an attack were viable more advanced techniques such as frequency analysis would not be necessary. However, even for short wordlists this technique is unlikely to work. To brute force the encryption scheme, you would need to know the exact order the wordlist was in before it was chunked up and assigned to the characters. For a wordlist of minimum size, there are already 8.24x10^90 different list orders. For context, an AMD Ryzen Threadripper 3990X could perform an estimated 2,356,230 million instructions per second [1]. Assuming that it is possible to generate and validate one table per second, it would take approximately 128904593*10^71 years to check every possible combination with such a processor. This number will only increase as wordlist size expands, though not as rapidly as the size of all possible combinations due to the fact order within a chunk does not matter. While it is possible that a significantly powerful computer could  brute force smaller wordlists given enough time, any wordlist of sufficient length should prove incredibly resistant to a brute force attack.

# Performing Frequency Analysis With both Ishmael and The Original File
The next technique that I attempted was to perform a frequency analysis using all the tools that I had available to me. While this attack is unrealistic, its goal was to show whether it is possible in a best-case scenario to brute force the encryption scheme. To provide myself with an encrypted file to work with, I first encrypted a test image below using the wordlist “smallwords.txt”. To learn more about the contents of this text file, you can read my previous report analyzing the performance of Ishmael. With the encrypted file in hand I performed a frequency analysis on the ciphertext to determine what the most common words were (Figure 1). 

![A table displaying the ten most common words contained within the ciphertext.](https://user-images.githubusercontent.com/47750499/101039569-e113fb80-3549-11eb-8981-33bf3a084117.png)
 
_Figure 1. The ten most common words in the ciphertext_


I then extracted the base64 encoding of the original file using the debug console within PyCharm and performed a frequency analysis on the characters within the file (Figure 2). 


![An image containing the nine most common characters in the base64 encoding of the previously encrypted file.](https://user-images.githubusercontent.com/47750499/101039901-f7ba5280-3549-11eb-88e5-634892ef7314.png)

_Figure 2. The ten most common characters in the base64 encoding_

With these two frequency lists in hand, I could check the encryption table in memory using the PyCharm debug console to see whether I could predict what each word may have corresponded to. As expected, the most common words in the ciphertext did indeed correspond to some of the most common letters in the base64 encoding of the encrypted files (Figure 3). 
 
![A table showing the 10 most common ciphertext words, associated with the characters they are encoding.](https://user-images.githubusercontent.com/47750499/101040318-191b3e80-354a-11eb-982c-fb92f7bb8c9b.png)

_Figure 3. 10 most common ciphertext words associated with character they are encoding._

This demonstrates the possibility of performing a successful frequency analysis attack against this encryption scheme should the attacker know the frequency of words in the ciphertext and characters within the base64 encoding of the target file. It is important to note that even in the top ten most common words the randomness does play some effect at obscuring the information. The character “t” for example, is only the 15th most common word in the ciphertext but appears in the top 10 most common words.  

# Performing Frequency Analysis with Low Information	
After proving that it is possible for an attacker with enough information to successfully perform a frequency analysis of the ciphertext, I wanted to analyze a more realistic scenario. After all, Ishmael’s keys are easy to regenerate if needed, and thus do not need to be stored long term. It is also unlikely that a user choosing to encrypt a file with Ishmael would keep the original copy on their computer. For these reasons, I assumed that in a more reasonable attack scenario the user would not have access to either the wordlist or the original file. However, I did assume that they knew the type of file that had been encrypted. This was to test whether a frequency analysis attack could be performed by performing frequency analysis on the base64 encodings of several similar files to create an average frequency, and then utilize that average frequency to crack the target file.
	
To test this, I tried two different file types, JPG image files and DOCX documents. I selected these files because they are common to many computer systems, are likely to be encrypted, and represent two different structures of files. .JPG files have much more variability, as different images will have vastly different encodings based on the color of each pixel. DOCX files on the other hand have a more rigid internal structure that I had assumed would make this averaging attack more effective.
	
Before I could try implementing this attack, I first had to see if there was any chance of it being effective. I sampled 10 files from my own “Pictures” and “Documents” drive on my PC, selecting 10 examples of each type of file. I then calculated the base64 encoding for each file and selected only the 10 most common characters from each. I then determined the frequency of these 10 most common characters. If I saw a significant number of characters being shared across the top 10 most common characters for each filetype, I knew the attack would be feasible, and I could progress. Tables 1 and 2 (included at the end of this page) show the full result for this averaging process. 
	
As you can see in these tables, this averaging attack seems to be infeasible, at least for the selected file types. There are very few characters in either table that appear in at least half of the encoded files. In addition, over half of the base64 character set is represented in both samples where only the top 10 characters were analyzed. These findings point to there being a great variety of character frequencies even within files of the same time. There are some assumptions that can be made. A, for example, is a common character in nearly all files because it encodes the binary value “000000”. Thus, it would likely be feasible to determine what some of the characters within the target file are using this frequency analysis technique. However, all words would have to be decoded, and without any strong commonalities between files of the same type, I am not confident a full decryption is reasonable through this averaging method. A larger sample set could impact these results and obtaining such a set of files and performing this analysis again is an area for further investigation.

#Conclusions
While I certainly think that it is possible for an attacker with enough information to use frequency analysis techniques to attack the Ishmael encryption scheme, it is indeed very resistant to this type of attack. For frequency analysis to be successful a significant amount of information seems to be required, and the attacker could simply use that information to decrypt the file through regular means. A strong computer may be able to brute force weaker wordlists, through as wordlist length expands this possibility decreases significantly. Overall, I would say my findings offer strong evidence that Ishmael is resistant to the techniques examined in real world conditions.

# Tables

||Table 1. Frequency of Top 10 Characters from Sampled DOCX Files||
| -- | -- | -- | 
|__Character__|__Count__|__Frequency__|
|A	|9	|0.09|
|Q	|7	|0.07|
|b	|6	|0.06|
|/	|6	|0.06|
|B	|6	|0.06|
|C	|6	|0.06|
|E	|5	|0.05|
|R	|4	|0.04|
|t	|3	|0.03|
|W	|3	|0.03|
|9	|3	|0.03|
|3	|3	|0.03|
|w	|3	|0.03|
|I	|3	|0.03|
|f	|2	|0.02|
|+	|2	|0.02|
|v	|2	|0.02|
|V	|2	|0.02|
|c	|2	|0.02|
|g	|2	|0.02|
|8	|1	|0.01|
|a	|1	|0.01|
|r	|1	|0.01|
|4	|1	|0.01|
|j	|1	|0.01|
|1	|1	|0.01|
|2	|1	|0.01|
|7	|1	|0.01|
|5	|1	|0.01|
|k	|1	|0.01|
|q	|1	|0.01|
|i	|1	|0.01|
|L	|1	|0.01|
|U	|1	|0.01|
|x	|1	|0.01|
|M	|1	|0.01|
|h	|1	|0.01|
|S	|1	|0.01|
|H	|1	|0.01|
|K	|1	|0.01|
|6	|1	|0.01|


||Table 2. Frequency of Top 10 Characters from Sampled JPG Files||
| -- | -- | -- | 
|__Character__|__Count__|__Frequency__|
|A	|8	|0.08|
|I	|6	|0.06|
|k	|6	|0.06|
|E	|5	|0.05|
|B	|4	|0.04|
|S	|4	|0.04|
|j	|4	|0.04|
|R	|3	|0.03|
|g	|3	|0.03|
|J	|3	|0.03|
|C	|3	|0.03|
|p	|3	|0.03|
|a	|3	|0.03|
|8	|3	|0.03|
|t	|3	|0.03|
|i	|2	|0.02|
|Z	|2	|0.02|
|y	|2	|0.02|
|U	|2	|0.02|
|q	|2	|0.02|
|V	|2	|0.02|
|c	|2	|0.02|
|x	|2	|0.02|
|4	|2	|0.02|
|l	|1	|0.01|
|M	|1	|0.01|
|Y	|1	|0.01|
|Q	|1	|0.01|
|K	|1	|0.01|
|F	|1	|0.01|
|N	|1	|0.01|
|m	|1	|0.01|
|L	|1	|0.01|
|1	|1	|0.01|
|O	|1	|0.01|
|P	|1	|0.01|
|r	|1	|0.01|
|G	|1	|0.01|
|u	|1	|0.01|
|b	|1	|0.01|
|s	|1	|0.01|
|2	|1	|0.01|
|h	|1	|0.01|
|/	|1	|0.01|
|H	|1	|0.01|