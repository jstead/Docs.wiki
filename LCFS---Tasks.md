VI

**Modes**

_I_ = insert mode

_Esc_ = Command mode. Moving around the file and entering vi commands e.g find

_:_ = EX mode, used to manipulate files e.g : then s/^/# / = at the start of the line (^) replace with #

**Commands**

_x_ =   Delete the character at the current cursor position

_dd_ = Cut the current line  
_u_ = undo the last command  
_n_ = next match in a search  
_:%s/*original*/*new*/gc_ = :%s = substitute everything from first to last line, GC = (G) substitute on each line, C = Confirm. y=change,a=do all,n=skip this substitute    
_Vi File1.log File2.log_ = this opens File1.log initially to move to File2.log use :n in command mode, to move back to File1.log use :N. :buffers shows file being edited, :buffer 1/2 will move to the relevant File.log



**Searching**
_f_ = searches the line for characters .e.g fh changes the curser to the next h character 
_/_ = searches the file .e.g /error searches the file for the word/phrase error

