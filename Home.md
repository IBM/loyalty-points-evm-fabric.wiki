# Short Name
Loyalty Points with Fabric EVM


# Short Description
Create a blockchain application for loyalty points with Fabric EVM


# Offering Type
Emerging Technologies


# Description
Ethereum brings a structured and innovative manner for writing smart contracts, and interacting with those smart contracts through libraries, for a decentralized application. Hyperledger Fabric provides a modular architecture, and a consensus protocols that do not require a native cryptocurrency.  This pattern illustrates how Ethereum tools like Solidity for writing smart contract, and web3.js library for interacting with the smart contract can be used in a blockchain application with a Hyperledger Fabric network. The pattern provides steps on deploying Fabric locally with EVM, and creating a proxy for interacting with the smart contract through a Node.js web application.


# Author
* Raheel Zubairy

# Code
* https://github.com/IBM/loyalty-points-evm-fabric


# Overview
This code pattern illustrates the Hyperledger Fabric EVM plugin which allows developers to create  blockchain application with EVM (Ethereum Virtual Machine) smart contract languages such as Solidity. This smart contract is deployed onto the EVM chaincode running on the Fabric peers. This pattern shows how a user, such as the member or partner for our loyalty points use case can interact with the smart contract through a fab proxy using the ethereum web3.js library.  

This code pattern is for developers looking to create blockchain applications with Hyperledger Fabric EVM incorporating Solidity smart contract. When the reader has completed this code pattern, they will understand how to:

* Deploying an instance of Hyperledger Fabric locally with EVM chaincode
* Starting a Fabric proxy to interact with the smart contract
* Interacting with the Solidity smart contract through web3 library
* Build a Node.js blockchain web application with web3 library

# Architecture

(In Readme)

# Flow
1. Partner would use a fab proxy for their account to access the blockchain network. The initial partner would deploy the smart contract to the blockchain network.
2. Partner accesses the web application through their proxy, to register on the network and view all transactions.
3. Member would use a fab proxy for their account to access the blockchain network
4. Member accesses the web application through their proxy, to register on the network, perform transactions to earn or redeem points from the partners on the network, and view all transactions.
5. The web application uses the ethereum web3.js library to execute smart contract
6. The smart contract executions are updated on the network with the EVM chaincode installed on the peers


# Included components
+ [Hyperledger Fabric v1.3](https://hyperledger.github.io/composer/latest/)
+ [Hyperledger Fabric EVM chaincode plugin](https://github.com/hyperledger/fabric-chaincode-evm)
+ [Ethereum web3.js](https://web3js.readthedocs.io/en/1.0/)
+ [Solidity](https://solidity.readthedocs.io/en/v0.4.25/)


# Featured technologies
* Blockchain
* Node.js

# Blog

Develop a blockchain application with Ethereum smart contract deployed on Hyperledger Fabric network

-by Raheel Zubairy

Ethereum has been and continues to be among the most popular blockchain framework for creating decentralized applications (dapps). They have made creating these blockchain applications convenient for developers with the tools they provide. They have introduced smart contract languages like Solidity which provide a clear methodology for writing smart contracts. The Ethereum web3 libraries has made creating blockchain applications straight forward for interacting with the smart contract.  The web3 library now is provided in multiple languages with web3.js as the most popular and original framework for javascript. In addition, Ethereum tools like Truffle and Ganache make it easier for developers to simulate Ethereum accounts and get started with creating decentralized applications with web3.

Hyperledger Fabric has been making big waves for permissioned networks particularly in the corporate implementation of blockchain. The modularity and flexibility of Fabric makes it great to deploy locally with docker peers and orderers, or hosting peers on the cloud, and even using it as a service such as IBM Blockchain.  Hyperledger Fabric's configurable architecture makes it great for use cases across industries and incorporating with different architectural frameworks. In addition, Fabric leverages consensus protocols that do not require a native cryptocurrency to incent costly mining or executing smart contracts, as compared to Ethereum applications which require Ether and uses "gas" to execute smart contracts.

The Fabric architecture has now allowed to use a Fabric-EVM plugin where a developer could write smart contracts with Ethereum languages such as Solidity, deploy this contract onto a Hyperledger Fabric network, and interact with this contract using web3 library through a fab proxy. This initiative brings the two worlds closer and opens door for Ethereum developers to deploy their smart contract on the Hyperledger Fabric network for their blockchain applications.

The pattern [Loyalty Points with Fabric EVM](https://github.com/IBM/loyalty-points-evm-fabric) demonstrates a customer loyalty points application using the Fabric-EVM plugin.  The application allows members to register on the network and perform transactions with partners on the network, which would be the companies part of the program. These transaction simulate earning points through purchases and redeeming points on certain deals.  All of these transactions are tracked by the smart contract, in addition to storing registered member and partner data.

Come check out how Ethereum smart contract and application can be deployed on Hyperledger Fabric network!


# Related Links
* https://github.com/hyperledger/fabric-chaincode-evm
* https://hyperledger-fabric.readthedocs.io/en/latest/
