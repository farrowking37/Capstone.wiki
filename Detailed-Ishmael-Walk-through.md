# Ishmael Encryption Sequence Overview
No matter which interface for Ishmael is used, the underlying program flow is the same. The steps in the Ishmael encryption sequence are as follows. While each of these steps will be analyzed in detail this section will serve as a brief overview of the process to help reduce confusion.
 Firstly, the user provides a wordlist to utilize as a key. This wordlist undergoes processing, first to remove any duplicates, and then to scramble the order of the words to increase security. Once this has been performed, the list is split into 65 lists of even size, and one list is assigned to each character in the base64 character set. This creates the dictionary used to encrypt files. The decryption table is also created at this time by iterating through all 65 lists and creating a dictionary where each word is a key indexing the character that word encodes. With these two translation dictionaries created, the encryption or decryption can occur. 
In the encryption process, the file is opened as bytecode, the bytecode is translated to base64, and each base64 character is converted into a randomly selected word from the list of all possible options stored in the encryption dictionary. The results are then saved in plaintext. The decryption process is the same, though in reverse, with the file being opened as plaintext, the words being converted back into base64 using the decryption dictionary, and the resulting base64 being converted back into bytecode and written to a file. The below diagram visually shows this sequence. 

 ![A flow chart describing the Ishmael Encryption Sequence.](https://user-images.githubusercontent.com/47750499/101035519-c2613500-3548-11eb-85ab-a18ff926fa91.png)

_Fig. 1. The Ishmael Encryption Sequence_

# Ishmael Encryption Sequence Example
By walking through an example of encrypting and decrypting a simple message the process can be understood more completely. For this example, we will be encrypting and decrypting the word “toast” stored in a .txt file on disk. The wordlist used will be small, only containing 130 words in total. 

## Step 1: Wordlist Processing
The first step in the Ishmael encryption process is to take and process the wordlist to be used as a key. First, the wordlist is read from the file, and stored in memory as a string. The text within this string is converted to lower case to aid in duplicate removal. This is accomplished by using the built in ‘text.lower()’ function within Python. Then, the string is converted to a list within memory. To improve the overall security of the program, the wordlist is then randomly shuffled. This increases the amount of variance produced by wordlists that are only different in one position. To accomplish this, the original string containing the wordlist is passed as the seed to Python’s randomization library. If the list is different in any way, the seed will be entirely different, and result in a different scramble. The screenshot below shows the code that accomplishes this.

![Python Code that accomplishes Seeded Randomization](https://user-images.githubusercontent.com/47750499/101036081-ed4b8900-3548-11eb-9c9b-c68657aa3b34.png)

_Fig. 2. Seeded Randomization. ‘text’ is the string representation of the list named ‘raw_words’_

After the list is shuffled, final processing is performed. First, punctuation is removed by creating a translation dictionary using the inbuilt “str.maketrans()” function. This dictionary maps the integer representation of each punctuation character to the Python None object. When used in conjunction with the “str.translate()” function, it removes these characters from a given string. A list comprehension is used to loop through all the words in the “raw_words” list, and strip any punctuation from each, saving the resulting list to a new variable named “words”.

![A python list comprehension to remove punctuation using the string.translate function](https://user-images.githubusercontent.com/47750499/101036675-166c1980-3549-11eb-837c-18171eb58622.png)

_Fig. 3. The List Comprehension used to Remove Punctuation_

After this is accomplished, any duplicate entries in the list must be removed. This accomplished by briefly casting the list as a set of keys in an ordered dictionary object. An ordered dictionary is like a regular dictionary within Python, though the object also retains the order of all keys within the dictionary. Since dictionary keys must be unique, any duplicate values are dropped by this casting. We can then cast the keys back into a list so they can be handled conventionally.

With duplicate values culled from the wordlist the master list must now be split into 65 evenly sized chunks. Each one of these chunks will be mapped to one of the possible characters in the base64 character set so that we can translate base64 text into randomly chosen words from the list. While base64 only has 64 characters used to encode data, it also includes a padding character that must be encoded when it appears so an extra list must be created for it. This chunking is accomplished using the function “divide_chunks()”, which utilizes a function written as part of a tutorial on the website “geeksforgeeks.org”. By calculating how many elements should be in each list, and passing this value to the function, a generator object that will yield chunks of that size until the list is empty is created. Since we want to handle all these chunks at once, the generator is cast back to a list once it is created. This is less memory efficient but creates an object that is easier to handle. 

With these chunks in hand, Ishmael now creates the encryption and decryption dictionaries, and stores them in memory. It starts by creating the encryption dictionary, which loops through all the characters in the base64 character set. For each of these characters, it adds it to the encryption dictionary as a key, indexing one of the chunks. An example of this structure is shown in the below screenshot.
 
![A PyCharm debug console, displaying the first few entries in an encryption dictionary](https://user-images.githubusercontent.com/47750499/101037047-300d6100-3549-11eb-945e-a36007e60bc1.png)

_Fig. 4. The first few entries in an example encryption dictionary_

To create the decryption dictionary, each of the list chunks is looped through. Each word in these lists are added as keys in the decryption dictionary, indexing the character that used to index them. Functionally, this is an inversion of the encryption dictionary. With both dictionaries created, the program completes the wordlist processing step. 
 
![image](https://user-images.githubusercontent.com/47750499/101037399-474c4e80-3549-11eb-9952-239a57763778.png)

_Fig. 5. The first few entries in an example decryption dictionary_

## Step 2: Encryption
Now that Ishmael has processed the wordlist files can be encrypted. This is accomplished by reading the bytecode of the file into memory. This bytecode is then translated into base64 encoded bytecode, and from base64 encoded bytecode translated into a base64 encoded string. These extra castings into a string makes the object much easier to handle, as strings are iterable within Python whereas bytecode objects are not by default. An empty list is created to store the ciphertext and the translation between the plaintext and the ciphertext begins. 

Firstly, the random seed must be reset. If this step is skipped, the resulting ciphertexts will be predictable, which adds a weakness to this encryption scheme. Then, the base64 encoded string representation of the file is iterated over. For each character, a random selection is made from the encryption dictionary. For example, when translating the base64 character ‘a’, it would be possible to select either the word ‘throne’ or the word ‘discovers’ as a substitution (see fig. 6.). The randomly selected word is appended to the end of the new list. This process is repeated until each base64 character in the string has been translated to a randomly selected option from the dictionary. The list is then converted back into a string, and the string is written to disk in a file at a location specified by the user.

In our example, the message “toast” is converted to the base64 string “dG9hc3QNCg==”. When the first character is encrypted, it can be converted to either the word “daughter” or the word “fire” according to our translation table (see fig. 6.). The word “daughter” is selected at random. However, if we repeat this process, it is possible for the other word in the list to be randomly selected instead. In this way larger wordlists will be exponentially more secure, as there are more and more possible encodings for each character, making it harder for a frequency analysis to be performed. Three different valid encodings for the message “toast” are shown in the screenshot below. 

![Three different text strings, each one describing a valid ciphertext for the message "toast"](https://user-images.githubusercontent.com/47750499/101037731-60ed9600-3549-11eb-8705-23ba6b9e7dd7.png)

_Fig. 6. Three Valid Ciphertexts for the Message “toast” when Using the Example Wordlist_

## Step 3: Decryption
The decryption process is much the same as the encryption process, just performed in reverse. First, the ciphertext is read from the disk, and saved as a string within memory. The string is then split back into a list. Then, using a list comprehension, the original base64 string is decrypted from the ciphertext by simply looking up what character each word represents in the decryption dictionary. This creates a list of all the original base64 characters in order, which is then converted to a string, then to bytecode, and rewritten as a file. Since every part of the bytecode is encoded, this process is lossless.
