# Stream Cipher Many-Time Pad Attack

## Overview

Data is encrypted by generating a keystream and XORing it with the plaintext ($C = P \oplus K$). If the same key is used to encrypt multiple different messages, an attacker can XOR two ciphertexts together to eliminate the key entirely:

$$C_1 \oplus C_2 = (P_1 \oplus K) \oplus (P_2 \oplus K) = P_1 \oplus P_2$$

This script uses two primary techniques:

1. Look specifically for the ASCII space character (`0x20`). When a space is XORed with a letter, it flips the case of that letter. recovery_key() function in decrypt.py votes on which positions are most likely spaces and uses that to reconstruct the key.
   
2. After getting the vague plaintext, we can guess the remaining characters and put that plaintext as the input for the file refine_key.py. By XORing the guessed plaintext with the target ciphertext, we can refine the key ($K = C \oplus P$). Applying this refined key to the other ciphertexts to confirm the accuracy.

## Usage
1. Ensure you have Python 3 installed.
2. Run the script from your terminal:

```bash
python decrypt.py
```

## Disclaimer

This project is for educational purposes only. Never reuse keys in real-world stream  implementations.
