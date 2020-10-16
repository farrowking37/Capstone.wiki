# Purpose
This page serves to walk through the basic theory behind Ishmael. Here I will discuss some of the basics behind using Ishmael, some best practices for using the program, as well as showing a diagram walking through the basic Ishmael encryption process.

# Ishmael Basics and Theory
Ishmael is a program of my own design. It operates as a form of encryption, encrypting any file into a series of words picked from a provided word list. It does this in a way that is resistant to frequency analysis, does not require that the original file or word list is maintained on disk for long periods of time, encrypts entirely within memory, and is completely reversible. 

It was designed initially as a data hiding mechanism, as the resulting encrypted files will appear to contain a series of random words. While perhaps suspicious, it may not be obvious to an untrained eye that a file encrypted by Ishmael could be translated back to the original file. However, in developing the application I realized it operates better as an extra, easy to add, layer of security. Since Ishmael can be used at nearly any step in the encryption process, is quick to encrypt and decrypt, and does not require long term key storage, it is easy to apply before or after another form of encryption is used on a file to make it harder to break. 

# Word List Construction Theory
The construction of the initial word list is the most important factor in overall Ishmael performance. A well constructed word list will both decrease initial startup time to create the two internal translation tables that Ishmael creates in memory, as well as decreasing the overall size of the final encrypted file. While any file that is encrypted by Ishmael will inevitably bloat to be significantly larger than the original file, this can be controlled for.

A performance analysis of various different types of word list construction found that the best word list for a balance of performance and protocol security is a word list containing first all combinations of one letter, then all combinations of two letters, then all combinations of three letters, etc. etc. This process should be repeated until the desired word list length is reached, where longer word lists offer greater security.

These lists perform well because it takes almost not time to cull duplicates from this list and the words themselves being short and easy to reduces the time python spends handling them, and the disk space it takes to write them. The more data that can be encoded with fewer characters the better. The file "smallwords.txt" which can be found [here](https://github.com/farrowking37/Capstone/blob/master/topics/AntiForensics/Data%20Hiding/Ishmael%20Performance%20Analysis/smallwords.txt) is an example of this principal, containing all words from a master list under 5 characters in length. This, however, is not the most efficient wordlist.

# Ishmael Flow Diagram
![diagram](https://user-images.githubusercontent.com/47750499/96312774-429ffb00-0fda-11eb-8e2a-7436b6fe8c3e.png)