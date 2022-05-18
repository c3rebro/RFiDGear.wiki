# Welcome to the RFiDGear Project! #

<details>
           <summary>Klicken um auf Deutsch weiter zu lesen</summary>

# Willkommen auf der RFiDGear Projekthomepage #

RFiD Karten Kodieren leicht gemacht mit RFiDGear. Verwenden Sie RFiDGear um Kodierungsaufgaben an zu legen und die Erstkodierung von Karten zu automatisieren.

Zweck von RFiDGear ist auch die Untersuchung von RFiD Chips.

# Funktionen #

* Allgemein
   * Unterscheidung zwischen verschiedenen Kartentypen (Mifare)
   * Schnellprüfung - So viele Informationen über die interne Struktur der Karte wie möglich erfahren.

* Mifare Klassik 1K, 2K and 4K
   * Datenblöcke lesen und Schreiben 
   * MAD (Mifare Application Direcory) Struktur anlegen und verwalten
   * Schlüssel und Zugriffsrechte bearbeiten und ändern

* Mifare DESFire, DESFireEV1, DESFireEV2:
   * Karten Formatieren
      * Vorhandene Applikationen löschen und Speicherplatz freigeben
   * Applikationen anlagen und entfernen
   * Dateien anlegen und entfernen
   * Applikationsschlüssel ändern
   * Daten mithilfe des integrierten Dateneditors lesen und schreiben

# #

### Vorraussetzungen

* .NET Framework 4.5.2 oder höher ([download](https://www.microsoft.com/en-us/download/details.aspx?id=42642) - im Bundle integriert ) 

# Einstieg #

Bitte gehen Sie die eizelnen Punkte auf der rechten Seite Schritt für Schritt durch um die vollständige Einrichtung zu erlernen.

***

</details>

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