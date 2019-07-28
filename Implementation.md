# Implementation Details
## File Management
While fetching a block of data, this module calculates the offset (block size x block number) that it needs to read from and reads the data directly from that offset.

The block files on the user end after download are merged together with the help of block serial number.

## Metadata Handling
The essential data captured by the metadata file includes the file hash, size of file and the number of blocks of data. This data needs to be present for every file to be shared.

While downloading a file, the metadata file is parsed first to get the file hash, size of file and number of blocks and requests are accordingly made to sources to send blocks.
## 6.1.3	Network Handling

The file list is broadcast over the network. All the other nodes which listen for the broadcast receive the message.

When user wants to download a file, the metadata file and the requested blocks of data are sent over TCP. 
