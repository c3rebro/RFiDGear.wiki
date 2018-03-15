# Welcome to the RFiDGear Project! #

<br/>
RFiDGear's intention is to program rfid tags. It will hopefully provide features for all mifare tags and maybe others in future releases. Please have a closer look to see how far i've got.

# Features #

Note: All manual actions can be added to a batch process as well.

* General
   * Distiguish between different Card Types (Mifare)
   * QuickCheck Feature - Read current Configuration

* Mifare Classic 1K, 2K and 4K
   * Read DataBlocks 
   * Write DataBlocks
   * Change Keys and Sector Trailer

* Mifare DESFire, DESFireEV1, DESFireEV2:
   * Format Card
      * Remove all APP IDs and free used Memory
   * Remove and Create App
   * Remove and Create File
   * Change App Keys
   * Read and Write Data to/from existing Files

### Requirements:

* Microsoft Windows 7 32/64bit (or later)
* .NET Framework 4.5.2 (or later - included)
* LibLogicalAccess 1.87 (or later - included)
* a tested PCSC compatibile Reader:
   + Omnikey 5321 
   + Sciel SCL3711


# Getting Started #

Please follow the Pages on the right to begin.