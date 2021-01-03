# Welcome to the RSAKeyManager wiki!

It is a demo project to demonstrate encryption and decryption of a **string** or **file** using RSA Algorithm

![RSA key manager screen](https://github.com/netjogi4u/RSAKeyManager/blob/master/RSAKeyManager/RSAKeyManager.png)

## Key Features
* Generate RSA keys ([Key size](https://en.wikipedia.org/wiki/Key_size): 512,1024,2048,3072,4096)
* Sign Text using private key
* verify signature using public key
* Encrypt text using public key
* Decrypt text using private key
* Encrypt File using public key
* Export public and private keys to **PEM** format ([PKCS#1](https://en.wikipedia.org/wiki/PKCS_1))
* Import public and private keys from **PEM** format ([PKCS#1](https://en.wikipedia.org/wiki/PKCS_1)) 
* support [OAEP Padding](https://en.wikipedia.org/wiki/Optimal_asymmetric_encryption_padding)
* support overflow (see details below)

## Extras
### Overflow
It is not an RSA standard. RSA key size has a limit to encrypt a string as shown in table below. when the length of string is greater than the size allowed by RSA key size. the encryption is done by breaking string into chucks.

| Key size | RSA Header no OAEP | RSA Header with OAEP | max bytes with OAEP | Max bytes no OAEP |
|-|-|-|-|-|
| 512 | 11 | 42 | 22 | 53 |
| 1024 | 11 | 42 | 86 | 117 |
| 2048 | 11 | 42 | 214 | 245 |
| 3072 | 11 | 42 | 342 | 373 |
| 4096 | 11 | 42 | 470 | 501 |

### File Encryption.
The algorithm is not designed to support file encryption as the number of bytes that can be encrypted is very small. same overflow technique is used to break bytes of file into blocks and encrypting every block separately, that makes the process extremely slow and not practically feasible from usability point of view. However this project sill enables user to be able to encrypt/decrypt file using RSA cryptography.

## Dependencies
[Bouncy Castle](http://www.bouncycastle.org/csharp/)

## Language / technology
Winform application C# (.net framework 4.7.2)