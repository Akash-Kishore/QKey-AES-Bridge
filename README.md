# QKey AES Bridge

An exploratory learning project connecting two areas of interest: quantum computing and classical file encryption. The motivation is to understand how quantum circuits and key-related concepts could eventually interact with established cryptographic tools.

## Repository contents

- [Codes/Setup.ipynb](Codes/Setup.ipynb): introductory Qiskit circuits and IBM Quantum Runtime setup examples.
- [Codes/cryptography.ipynb](Codes/cryptography.ipynb): file encryption/decryption experiments using Python cryptography, AES-CBC, random initialization vectors and PKCS7 padding.
- [Files/](Files/): sample input, encrypted and decrypted artifacts.

## Current status

The quantum-circuit examples and AES experiments are separate in this checkout. The encryption notebook uses fixed demonstration keys rather than a verified quantum-generated key pipeline. It does not implement a complete quantum key distribution (QKD) protocol, authenticated encryption or a production secure messaging system.

## Running the examples

Use Jupyter with Python cryptography and, for the quantum notebook, a compatible Qiskit and IBM Quantum Runtime environment. Adapt local paths and use your own securely configured credentials. Work only with files you are authorized to process; use non-sensitive test data.

Do not use the demonstration keys or unauthenticated CBC examples for protecting real data. This repository is for learning, not a security guarantee or claim of post-quantum cryptographic protection.
