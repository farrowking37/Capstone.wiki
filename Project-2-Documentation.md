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
There are two parts. The first shows the method, while the second discusses the behavior on other platforms.

[.zip Data Hiding Part 1](https://drive.google.com/file/d/1SyiyVdYKbEnDFrc15svcrYiDD5XZlgPu/view)

[.zip Data Hiding Part 2](https://drive.google.com/file/d/1t9ZV7dksK3EnM10x1CpA5ph_I5I6Y7RW/view)