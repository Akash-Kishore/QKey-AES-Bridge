# QKey AES Bridge

An exploratory learning project connecting two areas of interest: quantum computing and classical file encryption. The motivation is to understand how quantum circuits and key-related concepts could eventually interact with established cryptographic tools.

## Repository contents

- [Codes/Setup.ipynb](Codes/Setup.ipynb): introductory Qiskit circuits and IBM Quantum Runtime setup examples.
- [Codes/cryptography.ipynb](Codes/cryptography.ipynb): file encryption/decryption experiments using Python cryptography, AES-CBC, random initialization vectors and PKCS7 padding.
- [Files/](Files/): sample input, encrypted and decrypted artifacts.

## Current status

The two tracked notebooks contain separate quantum-circuit and AES experiments. Codes/Hybrid_Quantum_Cryptography/qntm-hybrid is a Git link without a .gitmodules mapping in this tree. Its source and any client-server implementation could not be verified. The encryption notebook uses fixed demonstration keys rather than a verified quantum-generated key pipeline. It does not implement a complete quantum key distribution (QKD) protocol, authenticated encryption or a production secure messaging system.

## Running the examples

Use Jupyter with Python cryptography and, for the quantum notebook, a compatible Qiskit and IBM Quantum Runtime environment. Adapt local paths and use your own securely configured credentials. Work only with files you are authorized to process; use non-sensitive test data.

Do not use the demonstration keys or unauthenticated CBC examples for protecting real data. This repository is for learning, not a security guarantee or claim of post-quantum cryptographic protection.

## Environment and sources

Use `jupyter lab` to open the two notebooks. The AES experiments use [cryptography](https://cryptography.io/). Setup uses [Qiskit](https://www.ibm.com/quantum/qiskit), [IBM Quantum Runtime](https://quantum.cloud.ibm.com/docs/en/api/qiskit-ibm-runtime), and Matplotlib for circuit display. Configure your own IBM credentials privately if using a cloud example. No project lockfile or automated test suite is included. Commands and notebook cells were untested during this review. The media under [Files/Original](Files/Original/) lack source and licensing records. Use your own sample files when reproducing the demo.
