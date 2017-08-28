## Short Name
Implementation of FDA Food Supplier Verification Program on Hyperledger Composer

## Short Description
In this journey, we capture the regulatory compliance logic for the Food Supplier Verification Program in a smart contract deployed on a business network.

## Offering Type
- Emerging Technologies

## Introduction

Initially, the supplier will transfer the food products to an importer who verifies the supplier, country, and food type all match with the correct identifiers. At the port of entry, the supplier is again checked against a list of known suppliers in a database (managed by the regulator). If the supplier is of type exempt, then transfer the products to the retailer. If the supplier is of type non-exempt, the products are then checked against a list of known food products in the database (managed by the regulator). If the food is an exempt product, then transfer it to the retailer. If the food is a non-exempt product, the importer must conduct the hazard analysis (either independently, or using a third-party). The supplier provides the hazard analysis report to the regulator. The regulator reviews compliance attestation and transfers the products to the retailer.

## Authors
- Ishan Gulhane

## Code
- https://github.com/IBM/BlockchainPublicRegulationFabric-Food.git

## Demo
- https://youtu.be/41hPy4g9rdE

## Overview
This Hyperledger Composer journey shows how to model Food Supplier Verification regulatory requirement for a distributed business network. A business network definition consists of model(.cto), script(.js) and ACL(.acl) files packaged and exported as an archive(.bna file). The archive file is then deployed to a Hyperledger Fabric network. The model files define the network participants, assets, and transactions. Script files present in lib directory implements the transactions. permissions.acl file defines the network permissions for participants. 

## Flow
![Architecture Diagram](https://github.com/IBM/BlockchainPublicRegulationFabric-Food/blob/master/images/archi.png)
- Install Hyperledger Composer development tools
- Configure and start Hyperledger Fabric network
- Generate the Business Network Archive file
- Deploy the Business Network Archive using Composer Playground
- (Alternative method) Deploy the Business Network Archive on Hyperledger Composer running locally

## Included components
- Hyperledger Fabric
- Hyperledger Composer

## Featured technologies
- Blockchain
- Containers
- Cloud

## Blog post
As the first enterprise distributed business networks begin to emerge, organizations are seeking to leverage these same networks to ease the burden of regulatory compliance. Regulator participation in business networks can help to automate the sharing of relevant transaction data. Any platform for building these networks must support the ability for compliant to be modeled and automated.

Hyperledger Composer enables developers with little to no blockchain experience to easily model a specific use-case, application, or network in a matter of hours. The “FDA Food Supplier Verification Program on Hyperledger Composer” provides a walkthrough for how a developer can use Hyperledger Composer to model a specific regulatory requirement for a distributed business network.

This journey creates a model for automating the compliance required when importing food from other countries. As part of the Food Safety Modernization Act, importers are required to attest to the conduct of a hazard analysis on food from suppliers that are not deemed exempt. This process was modeled in Composer through the review of the Federal Register specification and outlines the minimum number of participants involved in the transaction. The application automates the process of verifying supplier and food type information against a list of exempt organizations and items, removing the need for a costly and timely process of verification at the port of entry.

The demo demonstrates Hyperledger Composer’s ability to quickly model the assets, transactions, and participants involved in a business network. 


## Related links
- https://medium.com/@CazChurchUk/integrate-your-blockchain-with-anything-using-hyperledger-composer-and-nodered-4226676f7e54
- https://www.ibm.com/blogs/blockchain/category/blockchain-developers/hyperledger-fabric/
- https://www.ibm.com/blogs/insights-on-business/government/fabric-composer-accelerating-blockchain-time-value/
- https://developer.ibm.com/code/journey/create-a-to-do-list-app-using-blockchain/
- https://developer.ibm.com/code/journey/deploy-an-asset-transfer-app-using-blockchain/
