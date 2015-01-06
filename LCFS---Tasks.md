VI - editing and manipulating Files

**Modes**

_I_ = insert mode

_Esc_ = Command mode. Moving around the file and entering vi commands e.g find

_:_ = EX mode, used to manipulate files e.g : then s/^/# / = at the start of the line (^) replace with #

**Commands**

**x** =   Delete the character at the current cursor position  
**dd** = Cut the current line  
**u** = undo the last command  
**n** = next match in a search  
**:%s/orig/new/gc** = :%s = substitute everything from first to last line, GC = (G) substitute on each line, C = Confirm. y=change,a=do all,n=skip this substitute  
**Vi File1.log File2.log** = this opens File1.log initially to move to File2.log use :n in command mode, to move back to File1.log use :N. :buffers shows file being edited, :buffer 1/2 will move to the relevant File.log



**Searching**

**f** = searches the line for characters .e.g fh changes the curser to the next h character  
**/** = searches the file .e.g /error searches the file for the word/phrase error


**Archiving and compressing**

tar - bundles a group of files togeather into a single archieve (like .zip but .tar), tar can be used with gzip to create a comparessed tarball/tar file

**tar czf myfiles.tar.gz file[0-9]** =  tar file compressed with gzip  
**tar tvf filename.tar.gz ** = shows files in tar file

