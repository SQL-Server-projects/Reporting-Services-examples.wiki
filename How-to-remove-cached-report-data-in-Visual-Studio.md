### Go to Tools > External Tools...
#### Add a new tool with the following settings:
  - [ ] Title: ```Clear Report Data Cache```
  - [ ] Command: ```"%WinDir%\System32\cmd.exe"```
  - [ ] Arguments: ```/C DEL /S /Q "$(SolutionDir)\*.rdl.data"```
  - [ ] Check options: ```Use Output window & Close on exit```
<br>

<div style='float: center'>
  <img style='width: 600px' src="https://github.com/aduguid/SqlServerReportingServices/blob/master/Images/Wiki/visualstudioexternaltools.png"></img>
</div>

Now whenever you want to delete your report data cache, just go to Tools > Clear Report Data Cache.

<div style='float: center'>
  <img style='width: 600px' src="https://github.com/aduguid/SqlServerReportingServices/blob/master/Images/Wiki/visualstudiotoolsmenu.png"></img>
</div>

