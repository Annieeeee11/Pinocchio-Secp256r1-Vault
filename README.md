# Pinocchio Secp256r1 Vault
[![Rust](https://img.shields.io/badge/Rust-%23000000.svg?e&logo=rust&logoColor=white)](#)
[![Solana](https://img.shields.io/badge/Solana-9945FF?logo=solana&logoColor=fff)](#)

This is my implementation of the [Pinocchio Secp256r1 Vault Challenge](https://learn.blueshift.gg/en/challenges/pinocchio-secp256r1-vault) from Blueshift. This challenge teaches how to build a secure vault that uses Secp256r1 signatures for authentication, enabling modern authentication methods like passkeys and biometric authentication.

## What I Learned

By completing this challenge, I learned about:

1. **Secp256r1 Signatures**: How to use modern cryptography for blockchain authentication
2. **Fee Decoupling**: How to separate who pays fees from who authenticates
3. **Instruction Introspection**: How programs can check other instructions in the same transaction
4. **PDA Derivation**: How to create addresses using public keys
5. **Security Patterns**: How to prevent attacks like signature reuse and MEV

## Key Concepts

### What is Secp256r1?

Secp256r1 is an elliptic curve used in modern cryptography for digital signatures. In blockchain, it's used for:
- **Digital Signatures**: Proving ownership and authorizing transactions
- **Public Key Cryptography**: Creating secure key pairs for authentication
- **Transaction Verification**: Ensuring transactions come from authorized parties

## How It Works

### Deposit

When someone wants to deposit money into the vault:
1. They provide their Secp256r1 public key (from their biometric authentication)
2. The program creates a unique vault address based on that key
3. Money is transferred into that vault
4. The vault must be empty (no double deposits allowed)

**Key Learning**: The vault address is tied to the user's Secp256r1 key, not a traditional wallet. This means anyone with that biometric key can control the vault.

### Withdraw

When someone wants to withdraw money:
1. **Check the Signature**: The program looks at the next instruction in the transaction to verify a Secp256r1 signature
2. **Verify the Signer**: Make sure the signature matches the person who owns the vault
3. **Check the Message**: The signature includes who should receive the money and when it expires
4. **Verify Expiry**: Make sure the signature hasn't expired
5. **Transfer Funds**: If everything checks out, transfer the money

**Key Learning**: This process uses multiple security checks to prevent attacks. The signature must include the recipient and an expiry time to prevent someone from stealing it.

## Security Features

### 1. Signature Reuse Prevention
- Signatures expire after a certain time
- The recipient is included in what's signed
- This prevents old signatures from being reused

### 2. MEV Protection
- MEV stands for "Maximal Extractable Value", it's when attackers try to profit from transactions
- By including the recipient in the signature, we prevent attackers from changing who gets the money

### 3. Vault Isolation
- Each vault is tied to one specific Secp256r1 key
- Only the person with that key can access their vault

### 4. Instruction Introspection
- Programs can look at other instructions in the same transaction
- This lets us verify signatures that happen in separate instructions

## Building

To build the program:

```bash
cargo build-sbf
```
