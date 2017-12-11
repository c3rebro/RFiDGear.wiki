# Welcome to the RFiDGear Project! #

<br/>
The RFiDGear Application should be used to program rfid tags. It will hopefully provide features for all mifare tags and maybe others in future releases. Please have a closer look to see how far i've got.

# Features #

Note: All manual actions can be added to a batch process as well.

Mifare Classic:

+ Read DataBlock 0 to 3
+ Write DataBlock 0 to 3
   + DataBlock 3 contains the SectorTrailer therefore writing to Data Block3 means:
      * change Key A
      * change Key B
      * change Access Bits

Mifare Desfire, EV1, EV2:

+ Format entire Card (PICC known, or not set)
   + delete all found apps
   + free used memory
+ create / delete single application
+ create / delete single file
+ key changeover for picc and/or application if allowed
# #

### Requirements


# Getting Started #

Please follow the Pages on the right to begin.