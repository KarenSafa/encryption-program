

# Python Text Encryption & Decryption

A simple Python command-line program that encrypts and decrypts text using a randomly generated substitution cipher.

The program creates a shuffled encryption key and uses it to replace each supported character with another character. The same key is required to decrypt the encrypted text.

## Features

- **Text Encryption:** Converts normal text into encrypted text using a substitution cipher.
- **Text Decryption:** Converts encrypted text back to its original form using the same key.
- **Automatic Key Generation:** Creates an encryption key automatically if one does not exist.
- **Key Regeneration:** Allows you to generate a new encryption key.

## Requirements

- Python 3.x
- No external libraries required. The program uses Python's standard library.

## Installation

1. Clone this repository:

   ```bash
   git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
   ```

2. Navigate to the project directory:

   ```bash
   cd YOUR_REPOSITORY
   ```

3. Make sure the import statement in your Python file is correct:

   ```python
   from random import shuffle
   ```

4. Run the program:

   ```bash
   python main.py
   ```

   Replace `main.py` with your actual Python file name if it is different.

## How to Use

After running the program, you will see the following menu:

```text
1.Encryption
2.Decryption
3.re-encryption key
4.Exit
```

### 1. Encryption

Select option `1` to encrypt text.

The program will ask you to enter the text you want to encrypt and then display the encrypted result.

### 2. Decryption

Select option `2` to decrypt previously encrypted text.

Enter the encrypted text, and the program will display the decrypted result.

**Important:** You must use the same encryption key that was used to encrypt the original text.

### 3. Re-encryption Key

Select option `3` to generate a new random encryption key.

This replaces the existing key, so previously encrypted messages may no longer be decryptable with the new key.

### 4. Exit

Select option `4` to close the program.

## Encryption Key

The program automatically generates a file named:

```text
encryption key
```

This file stores the shuffled characters used for encryption and decryption.

**Important notes:**

- Do not delete or overwrite it if you need to decrypt previous messages.

## Supported Characters

The program uses characters from Python's:

- `ascii_letters`
- `digits`
- `punctuation`

Spaces and other characters outside these groups are not supported by the current implementation.

## Security Notice

This project is intended for learning and experimenting with basic encryption concepts.

It uses a simple substitution cipher and Python's `random.shuffle()`, which is not designed for cryptographic security. The encryption key is also stored as plain text.

**Do not use this program to protect passwords, personal information, or sensitive data.**

## Future Improvements

Possible improvements include:

- More secure random key generation.
- Password-protected encryption keys.
- File encryption and decryption.
- A graphical user interface.
