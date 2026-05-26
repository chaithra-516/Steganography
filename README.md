Image Steganography Using LSB Technique
Overview

This project implements Image Steganography using the Least Significant Bit (LSB) encoding technique in C.
It hides a secret file inside a 24-bit BMP image without noticeably affecting the image quality.

The application supports both:

Encoding → Hiding a secret file inside an image
Decoding → Extracting the hidden file from the encoded image

Supported secret file formats:

.txt
.c
.h
.sh
Features
Hide secret files inside BMP images
Extract hidden files from encoded images
Uses LSB bit manipulation technique
Supports command-line operation
Performs image capacity validation
Maintains original image appearance
Error handling for invalid inputs
Technologies Used
Programming Language: C
Concepts Used:
File Handling
Bitwise Operations
Dynamic Memory Allocation
Command Line Arguments
BMP Image Processing
Data Validation
Project Structure
.
├── main.c
├── encode.c
├── encode.h
├── decode.c
├── decode.h
├── common.h
├── types.h
├── beautiful.bmp
├── secret.txt
├── dest.bmp
└── decoded.txt
How LSB Steganography Works
Encoding Process
Read source BMP image
Validate image capacity
Copy BMP header
Encode:
Magic string
Secret file extension
Secret file size
Secret file data
Generate stego image (dest.bmp)
Decoding Process
Read encoded BMP image
Verify magic string
Decode:
File extension
File size
Secret data
Reconstruct original file
Compilation

Use GCC compiler:

gcc main.c encode.c decode.c -o stego
Usage
Encoding
./stego -e <source.bmp> <secret_file> [output.bmp]
Example
./stego -e beautiful.bmp secret.txt dest.bmp
Decoding
./stego -d <stego_image.bmp> [output_file]
Example
./stego -d dest.bmp decoded.txt
Sample Output
Encoding
Encoding : Opening required files
Checking image capacity
Encoding magic string done
Encoding secret file extension done
Encoding secret file size done
Encoding secret file data done
Encoding completed successfully
Decoding
Opening files completed
Decoding magic string successful
Decoding secret file extension successful
Decoding secret file size successful
Decoding secret file data successful
Decoding completed successfully
Key Challenges & Learnings
Implementing bit-level data manipulation using LSB encoding
Understanding BMP image structure and header handling
Managing file pointers and dynamic memory efficiently
Handling encoding/decoding validations and error cases
Limitations
Supports only 24-bit BMP images
Large secret files require larger image capacity
Does not provide encryption for hidden data
