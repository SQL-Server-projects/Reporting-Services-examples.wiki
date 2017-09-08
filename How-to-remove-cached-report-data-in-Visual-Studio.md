### Instructions
#### Go to Tools > External Tools...
Add a new tool with the following settings:
  - [ ] Title: ```Clear Report Data Cache```
  - [ ] Command: ```"%WinDir%\System32\cmd.exe"```
  - [ ] Arguments: ```/C DEL /S /Q "$(SolutionDir)\*.rdl.data"```
  - [ ] Check options: ```Use Output window & Close on exit```
<br>
Now whenever you want to delete your report data cache, just go to Tools > Clear Report Data Cache.

<br>

<h1 align="left">
  <img src="Images/Wiki/visualstudioexternaltools.png" />
</h1>