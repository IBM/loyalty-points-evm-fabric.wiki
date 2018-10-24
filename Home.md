# Short Name
Loyalty Points with Fabric EVM


# Short Description
Create a blockchain application for loyalty points with Fabric EVM


# Offering Type
Emerging Technologies


# Description
Hyperledger Fabric provides a blockchain network with a modular architecture and consensus protocols that do not require a native cryptocurrency.  Ethereum offers a structured and innovative option for writing smart contracts and interacting with those smart contracts through libraries, for a decentralized application. This code pattern illustrates how Ethereum tools -- like Solidity for writing smart contract and web3.js library for interacting with smart contracts -- can be used in a blockchain application with a Hyperledger Fabric network. The pattern provides steps for deploying Fabric locally with Ethereum Virtual Machine (EVM) and creating a proxy for interacting with the smart contract through a Node.js web application.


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

Hyperledger Fabric and Ethereum have been paving the way for creating blockchain applications.  They both provide developers with tools and architectural frameworks to create decentralized applications. The Fabric architecture has now allowed to use a Fabric-EVM plugin where a developer could write smart contracts with Ethereum languages such as Solidity.  They can deploy this contract onto a Hyperledger Fabric network, and interact with this contract using web3 library through a fab proxy. This initiative brings the two worlds closer and opens door for Ethereum developers to deploy their smart contract on the Hyperledger Fabric network for their blockchain applications. Thus combining the power of scale and security of Hyperledger with the ease of use of creating a smart contract with Solidity.

Hyperledger Fabric provides a permissioned network with a modular architecture providing for greater flexibility and resiliency. Fabric networks can be deployed locally with docker peers and orderers for development, hosted on the cloud, and even used as a service such as IBM Blockchain.  Hyperledger Fabric's configurable architecture makes it great for use cases across industries and incorporating with different architectural frameworks. In addition, Fabric leverages consensus protocols that do not require a native cryptocurrency to incent costly mining or executing smart contracts. 

Combining Fabric network with Ethereum tools makes it broader for blockchain application developers for the tools and structure to pick from.  Ethereum introduced smart contract languages like Solidity which provide a clear methodology for writing smart contracts. The Ethereum web3 libraries has made creating blockchain applications easier for developers for interacting with the smart contract.  The web3 library now is provided in multiple languages with web3.js as the most popular and original framework for javascript. In addition, Ethereum tools like Truffle and Ganache make it easier for developers to simulate Ethereum accounts and get started with creating smart contracts and developing decentralized applications with web3.  These applications now can be delivered on a Hyperledger Fabric network using the Fabric EVM plugin.

The pattern [Loyalty Points with Fabric EVM](https://github.com/IBM/loyalty-points-evm-fabric) demonstrates a customer loyalty points application using the Fabric-EVM plugin.  The application allows members to register on the network and perform transactions with partners on the network, which would be the companies part of the program. These transaction simulate earning points through purchases and redeeming points on certain deals.  All of these transactions are tracked by the smart contract, in addition to storing registered member and partner data.

Come check out how Ethereum smart contract and application can be deployed on Hyperledger Fabric network!


# Related Links
* https://github.com/hyperledger/fabric-chaincode-evm
* https://hyperledger-fabric.readthedocs.io/en/latest/
