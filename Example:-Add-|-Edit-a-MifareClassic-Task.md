Select the Menupoint below to Create a new Mifare Classic programming Task.

![](https://hyperstack.de/rfidgear/chm_en/Content/MainScreenMenu_AddClassicTask.png)

### Setup the Task Configuration

There are two different ways to perform read or write operations to a chip.

+ Create a Task you could use repeatedly for any amount of Chips:
   + The Task has an optional Description so you know what its intention is
   + The Task has to be created with an Index number so it could be executed it the right order
+ Apply a single Operation for only a few iterations or Debugging purposes

![](https://hyperstack.de/rfidgear/chm_en/Content/MFClassicDialog_SelectTask2.png)

You have 3 different Choices:

<details>
<summary><b>Read Data</b></summary> 
<br/>Specify a Sector Number you would like to Read from along with the correct Key to use. Depending on the Security Options applied to the Card you Could Perform a Read operation by using Key A OR Key B OR without Authentication at all. The Software will automatically detect the correct Authentication procedure depending on the information you supplied.

![](https://hyperstack.de/rfidgear/chm_en/Content/MFClassicDialog_ReadDataTask2.png)

</details>

<details>
<summary><b>Write Data</b></summary> 
<br/>Specify a Sector Number you would like to Write to along with the correct Key to use. Depending on the Security Options applied to the Card you Could Perform a Write operation by using Key A OR Key B. The Software will automatically detect the correct Authentication procedure depending on the information you supplied.

![](https://hyperstack.de/rfidgear/chm_en/Content/MFClassicDialog_WriteDataTask2.png)

</details>

