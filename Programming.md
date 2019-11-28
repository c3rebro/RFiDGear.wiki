There are several ways to apply read/modify/write actions to your rfid/nfc chips:

+ Apply a single Operation for only a few iterations or Debugging purposes by pressing the appropriate Button in the "Add/Edit xy Task" Dialog.
+ Or Create a Task you could use repeatedly for any amount of Chips:
   + The Task has an optional Description so you know what its intention is
   + The Task has to be created with an Index number so it could be executed it the right order

After you Created a Task it could be applied to the Chip using one of the following Menu Options:

<details>
<summary><b>Run all Tasks Once on Selected Chip</b></summary>
<br/><b>What it does </b><ul><li>Executes all Tasks in the Task List only one Time on the Chip you have currently Highlighted on the Left</li></ul><br/><b>What it needs: </b><br/><ul><li>Presence of a matching Chip on a supported Reader</li><li>Chip was recognized by Pressing "Ctrl+R" or selcting <em>"Programming" -> "Read Chip Public"</em></li></ul>

</details><br/>

<details>
<summary><b>Run Selected Task Once on Selcted Chip</b></summary>
<br/><b>What it does </b><ul><li>Executes the Selected Task(s) in the Task List only one Time on the Chip you have currently Highlighted on the Left</li></ul><br/><b>What it needs: </b><br/><ul><li>Presence of a matching Chip on a supported Reader</li><li>Chip was recognized by Pressing "Ctrl+R" or selcting <em>"Programming" -> "Read Chip Public"</em></li></ul>

</details><br/>

<details>
<summary><b>Run Selected Tasks automatically</b></summary>
<br/><b>What it does </b><ul><li>Executes the selected Task(s) in the Task List every Time a new Chip was recognized.</li></ul><br/><b>What it needs: </b><br/><ul><li>Presence of a matching Chip on a supported Reader</li><li>Chip was recognized by Pressing "Ctrl+R" or selcting <em>"Programming" -> "Read Chip Public"</em></li></ul>

</details><br/>

<details>
<summary><b>Run all Tasks automatically</b></summary>
<br/><b>What it does </b><ul><li>Executes all Tasks in the Task List every Time a new Chip was recognized.</li></ul><br/><b>What it needs: </b><br/><ul><li>Presence of a matching Chip on a supported Reader</li><li>Chip was recognized by Pressing "Ctrl+R" or selcting <em>"Programming" -> "Read Chip Public"</em></li></ul>

</details><br/>

![](https://hyperstack.de/rfidgear/chm_en/Content/MainScreenMenu_PerformTask.png)