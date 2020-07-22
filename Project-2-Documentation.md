# Video Documentation of Data Hiding Techniques

## Least Significant Bit Stego in JPG Images

### Introduction
Least Significant Bit Steganography is a data hiding technique that can be used in order to disguise the presence of data on your computer. 

### Methodology
Least Significant Bit Steganography is most commonly performed on image files, though this technique could be adapted to other formats such as video and audio given enough experience and expertise with the formats. The technique is fairly simple. By altering the least significant bit in each byte (i.e. flipping the bit in the 1's place) you can encode an entire file while only adjusting the value of each byte by one at the very most. These bytes are used to encode what colors should be rendered where, and adjusting any of the bytes by one will result in a change that is nearly impossible to notice with the human eye. This technique can be performed manually, though most users attempting it will download a tool like [JSteg](https://github.com/lukechampine/jsteg) in order to perform the technique for them. 

### Video Demonstration and Discussion
[Least Significant Bit Stego in JPG images](https://drive.google.com/file/d/1sCZs9f4zv1RhukvIpD4MmkJ5DRGo-jOb/view?usp=sharing)


## NTFS Alternative Data Streams
[NTFS Alternative Data Streams](https://drive.google.com/file/d/1pkqEMRWcjoqBwm4-fXX4ClX_rkqkEkMN/view?usp=sharing)


## Data Hiding in .zip Archives
There are two parts. The first shows the method, while the second discusses the behavior on other platforms.

[.zip Data Hiding Part 1](https://drive.google.com/file/d/1SyiyVdYKbEnDFrc15svcrYiDD5XZlgPu/view)

[.zip Data Hiding Part 2](https://drive.google.com/file/d/1t9ZV7dksK3EnM10x1CpA5ph_I5I6Y7RW/view)