# hybrid-pqc-key-exchange
A practical implementation of ML-KEM and hybrid ML-KEM/X25519 key exchange using Python, C, and liboqs.

# Hybrid Post-Quantum Key Exchange

A practical implementation of post-quantum and hybrid key establishment using:

- ML-KEM-768
- X25519
- HKDF
- Python
- C
- liboqs

## Project goals

1. Implement a basic ML-KEM encapsulation and decapsulation prototype in Python.
2. Reimplement the protocol in C using liboqs.
3. Build a hybrid ML-KEM/X25519 key exchange.
4. Add network communication between separate Alice and Bob processes.
5. Add correctness tests, tampering tests, and performance benchmarks.

## Protocol overview

Bob generates an ML-KEM key pair:

\[
(pk_B, sk_B) \leftarrow \mathsf{KeyGen}()
\]

Alice encapsulates a shared secret:

\[
(CT, K_A) \leftarrow \mathsf{Encaps}(pk_B)
\]

Bob decapsulates:

\[
K_B \leftarrow \mathsf{Decaps}(sk_B, CT)
\]

Correctness requires:

\[
K_A = K_B
\]

The hybrid version will combine ML-KEM and X25519:

\[
K_{\text{final}}
=
\mathsf{HKDF}
\left(
K_{\text{ML-KEM}}
\parallel
K_{\text{X25519}}
\right)
\]

## Status

Initial project setup.
