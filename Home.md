## Introduction
The world is gradually moving towards a digital age, with the idea of connecting each and every individual and their devices. We have access to huge volume of information at our fingertips and there is a need to enable faster sharing of information. 
In a typical LAN environment, bandwidth gets throttled when a single source serves to multiple clients that connect to it. This project aims to tackle this problem, and try to create an application to enable faster sharing of files in a LAN environment.

### Problem Domain
The optimisation of transfer of redundant data over network between different clients in a LAN based environment, file handling is optimised as a part of this project.

### Scope of the Project
This project aims to create an application that will provide users, in a LAN environment, a simple and efficient method to share large files with each other. A user will be able to view all files that have been shared, and will be able to download a file, given that at least one other user has the file and is online. The user will also be able to share any file with everyone on the same LAN.

### Assumptions
The following assumptions are made for the project:

* If a user wants to download a file that has been shared, it is assumed that at least one system who has the file is currently online.
* A user doesn't directly modify the metadata file to random values.

### Related Study
There have been many projects that have successfully tackled similar issues. [LANShark](http://lanshark.29a.ch/en/About.html) is a LAN file sharing tool that supports Peer-to-Peer file sharing but doesn't support distributed downloads. [p300](http://p300.eu) is also a popular LAN file sharing tool which works on Peer-to-Peer model but doesn't support distributed downloads. These projects have been successful but didn't support distributed downloads. 
This project is aimed at solving the problem of distributed file download from various clients.