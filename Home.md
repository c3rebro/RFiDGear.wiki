# Welcome to the RFiDGear Project! #

![mfDesfireSuccess](https://messgeraetetechnik-hansen.de/rfidgear/rfidgear_loaded_tasks.jpg)

<br/>
RFiDGear's intention is to program / encode rfid tags. It will hopefully provide features for encoding all available mifare tags and maybe other rfid tags in future releases.

# Features #

Note: All manual actions can be added to a batch process as well.

* General
   * Distiguish between different Card Types (Mifare)
   * QuickCheck Feature - Read current Configuration
   * Logic function - Create a variable and use it as execute condition for another task.
       * Possible logic checks are:
       * AND, OR, NAND, NOT, NOR - all associated tasks must have the desired execute condition
       * Count - the count of associated tasks must met the <, <=, =, => or > operator
       * Compare - the value specified must met the added variable by the specified operator <, <=, =, => or >
   * Report function - Fill out PDF-Forms depending on the specified task-results

* Mifare Classic 1K, 2K and 4K
   * Read and Write DataBlocks with integrated Data Editor
   * Create and Modify MAD (Mifare Application Directory) Structure
   * Change Keys and Sector Trailer with integrated Access Bits Editor

* Mifare DESFire, DESFireEV1, DESFireEV2:
   * Format Card
      * Remove all APP IDs and free used Memory
   * Remove and Create App
   * Remove and Create File
   * Change App Keys
   * Read and Write Data with integrated Data Editor

### Requirements:

* Microsoft Windows 7 32/64bit (or later)
* .NET Framework 4.5.2 (or later - included)
* LibLogicalAccess 1.87 (or later - included)
* a tested PCSC compatibile Reader:
   + Omnikey 5321 
   + Sciel SCL3711


# Getting Started #

Please follow the Pages on the right to begin.