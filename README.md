HelloWorld – Smart Contract (Solidity)

This is a very simple smart contract written in Solidity, created to demonstrate how a basic public on-chain variable works.

📄 About the Contract

The HelloWorld contract contains a single public variable named message, initialized with:

"Hello World with ARC"


Since it is declared as public, the Solidity compiler automatically generates a getter function, allowing anyone to read the value directly from the blockchain.

🧱 Contract Code
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.30;

contract HelloWorld {
    string public message = "Hello World with ARC";
}

🚀 Purpose

This contract serves as:

A beginner-friendly example for learning Solidity

A simple test for deploying or interacting on networks such as ARC

A base template for more advanced smart contracts

🛠️ How to Deploy & Run

Open Remix IDE: https://remix.ethereum.org

Create a new file named HelloWorld.sol

Paste the code above

Compile using version 0.8.30 or compatible

Deploy the contract with your connected wallet

Once deployed, read the message value directly in Remix

📬 Interaction

After deployment, anyone can:

Read the on-chain message

Use this contract as a foundation for inheritance or extensions

There are no write functions, so the value is immutable once deployed.

📄 License

This project is licensed under the MIT License, allowing free use, modification, and distribution.
