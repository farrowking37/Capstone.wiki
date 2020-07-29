# Video Documentation of Data Hiding Techniques

## Least Significant Bit Stego in JPG Images

### Introduction
Least Significant Bit Steganography is a data hiding technique that can be used in order to disguise the presence of data on your computer. 

### Methodology
Least Significant Bit Steganography is most commonly performed on image files, though this technique could be adapted to other formats such as video and audio given enough experience and expertise with the formats. The technique is fairly simple. By altering the least significant bit in each byte (i.e. flipping the bit in the 1's place) you can encode an entire file while only adjusting the value of each byte by one at the very most. These bytes are used to encode what colors should be rendered where, and adjusting any of the bytes by one will result in a change that is nearly impossible to notice with the human eye. This technique can be performed manually, though most users attempting it will download a tool like [JSteg](https://github.com/lukechampine/jsteg) in order to perform the technique for them. 

### Video Demonstration and Discussion
[Least Significant Bit Stego in JPG images](https://drive.google.com/file/d/1sCZs9f4zv1RhukvIpD4MmkJ5DRGo-jOb/view?usp=sharing)


## NTFS Alternative Data Streams

### Introduction
NTFS Alternative Data Streams are a feature of the NTFS file system that allows for additional data to be stored alongside a file. While there are legitimate uses for these streams I will be discussing the data hiding potential of this simple technique

### Methodology
The NTFS file system has the concept of a data stream. Every file by default has at least one default stream where all the data for the file is stored. However, multiple streams of data can be associated with a file. In legitimate use, these streams are often used to store metadata about the file, or other information that a program may need to process the file that should not be included within the file itself. However, it is fairly easy to simply create a data stream of your own and add textual information to it. In Windows, this can be performed in Powershell using the technique shown in the video below. Since these streams are not reported in the file size and can be created in any file alternative data streams are an incredibly useful tool in file hiding. This technique is often limited to Windows environments as both MacOS and most Linux distributions use other file system formats by defualt. 

### Video Demonstration and Discussion
[NTFS Alternative Data Streams](https://drive.google.com/file/d/1pkqEMRWcjoqBwm4-fXX4ClX_rkqkEkMN/view?usp=sharing)


## Data Hiding in .zip Archives

### Introduction
Data hiding in .zip archives exploits the structure of the .zip file format in order to make files within the archive disappear from common end user views. 

### Methodology
The .zip file format is structured fairly simply. The majority of the file is taken up by data entries. These entries are comprised of a header describing what the file is, and the contents of the compressed file immediately afterwards. At the end of the file is a central directory. The directory retains a few key pieces of information about the .zip drive, but most importantly retains the position of the first entry in memory. In that way when a .zip file is opened by software it simply has to read the end of the file to learn where to start reading, and reads all bits from beginning until it reaches the central directory again. This can be exploited simply by altering the value of this pointer to direct the reader to a file other than the first actual entry in the .zip. Any files that were listed in the archive prior will still be retained within the file, but will not appear or extract when viewed with certain utilities. Recovering the file is as simple as editing the pointer to actually begin at the start of the file as intended. This can be a great way to pass large amounts of data secretly, as .zip files are fairly common and it would not be suspicious to attach one to an email. 

### Video Demonstration and Discussion
There are two parts. The first shows the method, while the second discusses the behavior on other platforms.

[.zip Data Hiding Part 1](https://drive.google.com/file/d/1SyiyVdYKbEnDFrc15svcrYiDD5XZlgPu/view)

[.zip Data Hiding Part 2](https://drive.google.com/file/d/1t9ZV7dksK3EnM10x1CpA5ph_I5I6Y7RW/view)

## CipherPOC

### Introduction
CipherPOC is a proof of concept for a cipher that I have designed. It allows for the translation of standard ascii mixed text into a series of words picked from a wordlist allowing for one to many translation from characters to words. This technique is resistant to frequency analysis, and has room to develop into several interesting areas.

### Demonstration and Discussion
[CipherPOC Demonstration and Discussion](https://drive.google.com/file/d/1omF5TblRreOh89dY4m25yXJDV1HAodTd/view?usp=sharing)