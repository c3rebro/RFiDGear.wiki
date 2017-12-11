# Welcome to the RFiDGear Project! #

<br/>
RFiDGear's intention is to program rfid tags. It will hopefully provide features for all mifare tags and maybe others in future releases. Please have a closer look to see how far i've got.

# Features #

Note: All manual actions can be added to a batch process as well.

**Mifare Classic:**

+ Read DataBlock 0 to 3
+ Write DataBlock 0 to 3
   + DataBlock 3 contains the SectorTrailer therefore writing to Data Block3 means:
      * change Key A
      * change Key B
      * change Access Bits

**Mifare Desfire, EV1, EV2:**

+ Format entire Card (PICC known, or not set)
   + delete all found apps
   + free used memory
+ create / delete single application
+ create / delete single file
+ key changeover for picc and/or application if allowed
+ read / write data to files
# #

### Requirements:

* Microsoft Windows 7 32/64bit (or later)
* .NET Framework 4.5.2 (or later - included)
* LibLogicalAccess 1.87 (or later - included)
* a tested PCSC compatibile Reader:
   + Omnikey 5321 
   + Sciel SCL3711


# Getting Started #

Please follow the Pages on the right to begin.