# Welcome to the RFiDGear Project! #

![mfDesfireSuccess](https://messgeraetetechnik-hansen.de/rfidgear/rfidgear_loaded_tasks.jpg)

<br/>
RFiDGear is a rfid encoding application to encode rfid tags. In the following explanation all kind of contactless rfid devices are called "chips". The goal is to create executable "tasks" that can handle different types of data manipulation on a chip as well as non-chip related tasks (like filling pdf form-fields).

Each of these tasks has:

   - a user selected textual description what it does
   - a number to define its position and execution order
   - an execute result like for example "no error"
   - an execute condition which references a previously executed task (optional)

# Features and Task-Types#

Note: All manual actions can be added to a batch process as well.

* General Feature
   * QuickCheck Feature - Read current chip configuration (e.g. KeySettings on a Desfire)
* General RFID-Task
   * Check Card Type
   * Check UID
* General NON-RFID-Task
   * Logic function - Create a variable and use it as execute condition for another task.
     Possible logic checks are:
       * AND, OR, NAND, NOT, NOR - all associated tasks must have the desired execute condition
       * Count - the count of associated tasks must met the <, <=, =, => or > operator
       * Compare - the value specified must met the added variable by the specified operator <, <=, =, => or >
   * Report function - Fill out PDF-Formfields depending on the specified task-results

* Mifare Classic 1K, 2K and 4K
   * Read and Write DataBlocks with integrated Data Editor
   * Check if a sector is in Transport Configuration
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