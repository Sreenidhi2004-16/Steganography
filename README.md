# 🖼️ LSB Image Steganography

## 1. Project Title
**LSB (Least Significant Bit) Image Steganography on BMP Images**

## 2. Project Overview
Steganography hides information inside an ordinary-looking file. This project hides a secret text file inside a `.bmp` image by replacing the least significant bit of the image bytes with the bits of the secret data. The change is invisible to the eye, and the hidden file can be recovered later with the decode option.

## 3. Features
- **Encode**: hide a secret file inside a BMP image
- **Decode**: extract the hidden file from a stego image
- Checks that the image is large enough for the secret data
- Uses a magic string (`#*`) so decoding can tell whether an image really contains hidden data
- Stores the secret file's extension, size and data, so the file is restored in its original form
- Copies the BMP header and remaining image data unchanged
- Validates file names and extensions, and handles file errors
- Optional output file names for both encode and decode

## 4. Technologies Used
- C programming language
- GCC compiler
- Linux / Unix terminal
- BMP image format

## 5. Concepts Used
- Bitwise operators (shift, AND, OR) for LSB manipulation
- Binary file handling (`fread`, `fwrite`, `fseek`)
- BMP file structure (header, width, height, pixel data)
- Structures and enums
- Command-line arguments
- Image capacity calculation (8 image bytes per hidden byte)
- Modular programming (separate encode and decode modules)

## 6. Project Structure
```
Steganography/
├── main.c        # Operation selection (-e / -d)
├── encode.c      # Encoding logic
├── encode.h
├── decode.c      # Decoding logic
├── decode.h
├── common.h      # Magic string
├── types.h       # Status and operation enums
├── beautiful.bmp # Sample source image
├── secret.txt    # Sample secret file
└── stego.bmp     # Sample encoded image
```

## 7. Compilation Instructions
```bash
gcc *.c -o a.out

# Encode
./a.out -e <source.bmp> <secret_file> [output.bmp]

# Decode
./a.out -d <stego.bmp> [output_file_name]
```

## 8. Sample Output
```
$ ./a.out -e beautiful.bmp secret.txt stego.bmp
Arguments validated successfully
File opened succesfully
width = 1024
height = 768
Hurry! The secret data can fit in the source image
Header file successfully copied
Entered magic string successfully
Encoded secret file extention size successfully
Encoded secret file extention successfully
Encoded secret file size successfully
Encoded secret file data successfully
The remaining image data successfully copied from source file to destionation file
Successfully encoded!

$ ./a.out -d stego.bmp output
Arguments validated successfully
Stego image opened successfully
Magic string decoded successfully
Secret file extension size = 4
Secret file extension = .txt
Secret file size = 27 bytes
Output file created: output.txt
Secret data decoded successfully
Successfully decoded!

$ cat output.txt
Shuuuu...!!! This is secret
