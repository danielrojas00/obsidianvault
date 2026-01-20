---
kindle-sync:
  bookId: '3575'
  title: Introduction to Computer Organization
  author: Robert G. Plantz
  highlightsCount: 44
---
# Introduction to Computer Organization
## Metadata
* Author: [[Robert G. Plantz]]

## Highlights
Controls the flow of data to and from memory and I/O devices. — location: [465]() ^ref-7167

---
The CPU performs arithmetic and logical operations on the data. — location: [466]() ^ref-20112

---
Provides storage that is readily accessible to the CPU and I/O devices for the instructions to the CPU and the data they manipulate. — location: [467]() ^ref-19118

---
A physical communication pathway with a protocol specifying exactly how the pathway is used. — location: [470]() ^ref-12278

---
The address bus is used to specify a specific memory location or an I/O device. — location: [472]() ^ref-58526

---
Program data and program instructions flow on the data bus. — location: [473]() ^ref-3856

---
The control bus carries signals that specify how each of the subsystems should be using the signals on the other buses. — location: [474]() ^ref-26699

---
Peripheral Component Interconnect Express (PCI-E) bus. — location: [478]() ^ref-22880

---
the PCI-E bus carry addresses and data, but at different times. — location: [478]() ^ref-64174

---
program consists of a sequence of instructions stored in memory. — location: [480]() ^ref-57198

---
The editor program sees the source code for your new program as data, which is typically stored in a file on the disk. Then you use a compiler to translate the high-level language statements into machine code instructions that are stored in a disk file. Just as with the editor program, the compiler program sees both your source code and the resulting machine instructions as data. — location: [482]() ^ref-31948

---
The CPU executes the program by reading, often called fetching, — location: [487]() ^ref-60469

---
When the CPU is ready to execute the next instruction in the program, — location: [488]() ^ref-51609

---
the location of that instruction in memory is placed on the address bus. The CPU also places a read signal on the control bus. The memory subsystem responds by placing the instruction on the data bus, where the CPU can then copy it. If the CPU is instructed to read data from memory, the same sequence of events takes place. — location: [489]() ^ref-33559

---
the CPU is instructed to store data in memory, it places the data on the data bus, places the location in memory where — location: [492]() ^ref-2261

---
the data is to be stored on the address bus, and places a write signal on the control bus. The memory subsystem responds by copying the data on the data bus into the specified memory location. — location: [493]() ^ref-6669

---
An interpreter is a program that translates the programming language into machine instructions, but instead of saving the instructions in a file, they are immediately executed. — location: [495]() ^ref-22073

---
compiler to translate the programming language into an intermediate shorthand language that is stored in a file that can be executed by an interpreter. — location: [496]() ^ref-51298

---
Hexadecimal digits are especially convenient when we need to specify the state of a group of, say, 16 or 32 switches. — location: [697]() ^ref-39106

---
A single bit isn’t usually useful for storing data. The smallest number of bits that can be accessed at a time in a computer is defined as a byte. In most modern computers, a byte consists of eight bits, but there are exceptions to the eight-bit byte. — location: [703]() ^ref-31092

---
In the C and C++ programming languages, prefixing a number with 0x—that’s a zero and a lowercase x—specifies that the number is expressed in hexadecimal, and prefixing a number with only a 0 specifies octal. C++ allows us to specify a value in binary by prefixing the number with 0b. — location: [706]() ^ref-12975

---
Here random access means that it takes the same amount of time to access any byte in the — location: [893]() ^ref-47608

---
memory, — location: [894]() ^ref-46535

---
We contrast RAM with sequential access memory (SAM), where the amount of time it takes to access a byte depends on its position in some sequence. — location: [894]() ^ref-8201

---
The address of a specific byte never changes. — location: [901]() ^ref-26478

---
However, the state (content) of each of the bits—either 0 or 1—in any given byte can be changed. — location: [902]() ^ref-20696

---
The first 16 bytes in memory have the addresses 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, a, b, c, d, e, and f. Using the notation — location: [906]() ^ref-59606

---
The content of each byte is represented by two hexadecimal digits, which specify the exact state of the byte’s eight bits. — location: [953]() ^ref-37249

---
we can represent up to 2n different values in n bits. — location: [958]() ^ref-5645

---
To store it in computer memory, the programmer must decide how to encode the data in zeros and ones. — location: [961]() ^ref-29594

---
When translating either of these statements into machine code, the compiler must do two things: Store each of the characters in a location in memory where the control unit can access them Generate the machine instructions to write the characters on the screen — location: [968]() ^ref-21606

---
Characters — location: [963]() ^ref-19748

---
you will almost always be manipulating text strings, which are arrays of characters. — location: [964]() ^ref-44448

---
Character Encoding The most common standard for encoding characters for computer storage is Unicode UTF-8. — location: [972]() ^ref-17335

---
It uses from — location: [973]() ^ref-18581

---
one to four bytes for storing a number called a code point, which represents a character. A Unicode code point is written as U+h, where h is four to six hexadecimal digits. The operating system and display hardware associate one or more code points with a glyph, which is — location: [973]() ^ref-40629

---
UTF-8 is backward compatible with an older standard, the American Standard Code for Information Interchange (ASCII—pronounced “ask-ee”). ASCII uses seven bits to specify each code point in a 128-character set, which — location: [978]() ^ref-3567

---
contains the English alphabet (uppercase and lowercase), numerals, special characters, and control characters. — location: [980]() ^ref-59890

---
UTF-8 uses one byte per character to store code points U+0000 to U+007F. Bits 6 and 5 in the byte (recall that bits are numbered from right to left, starting with 0) specify the four groups of characters, — location: [1071]() ^ref-63740

---
In Pascal (another programming language), the length of the string is specified by the first byte in the string, which is taken to be an eight-bit unsigned integer. — location: [1153]() ^ref-45175

---
Binary Coded Decimal (BCD) is another code for storing integers. — location: [1171]() ^ref-10568

---
bits for each decimal digit, — location: [1172]() ^ref-12064

---
With only 10 of the possible 16 combinations being used, we can see that six bit patterns are wasted. This means that a 16-bit storage location has a range of 0 to 9,999 for values if we use BCD, compared to a range of 0 to 65,535 if we use binary, so this is a less efficient use of memory. — location: [1205]() ^ref-52896

---
is a format string, which is a text string made up of ordinary characters (except %) to display on the screen. — location: [1337]() ^ref-42329

---
