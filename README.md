<div align="center">

<img src="https://img.shields.io/badge/Hardhat-3_Beta-F7DF1E?style=for-the-badge&logo=hardhat&logoColor=black" alt="Hardhat 3 Beta">
<img src="https://img.shields.io/badge/Node.js-Test_Runner-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js Test">
<img src="https://img.shields.io/badge/viem-Ethereum-1E4B6E?style=for-the-badge&logo=ethereum&logoColor=white" alt="viem">
<img src="https://img.shields.io/badge/Solidity-363636?style=for-the-badge&logo=solidity&logoColor=white" alt="Solidity">

# 🔥 Hardhat 3 Beta Project

## Node.js Test Runner + viem Integration

*A next-generation smart contract development experience*

</div>

---

## 📖 Overview

Welcome to the **Hardhat 3 Beta** showcase project! This repository demonstrates the powerful synergy between Hardhat's latest features, the native Node.js test runner (`node:test`), and the modern Ethereum library `viem`.

### 🎯 What Makes This Special

| Feature | Benefit |
|---------|---------|
| **Native Node.js Testing** | No more Jest/Mocha setup headaches |
| **viem Integration** | Type-safe, modern Ethereum interactions |
| **Foundry-Compatible Tests** | Write Solidity tests once, run everywhere |
| **OP Mainnet Simulation** | Test realistic scenarios locally |

---

## 🚀 Key Features

### ✅ Native Node.js Test Runner

```typescript
import { test, describe } from 'node:test';
import assert from 'node:assert';

describe('Counter Contract', () => {
  test('should increment counter', async () => {
    const { result } = await counter.read.increment();
    assert.equal(result, 1n);
  });
});
