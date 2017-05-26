**# Basic permission/prompt settings**

`set nobeep`                           ## Doesn't beep you on file expansion        
`umask  002`                           ## Set default file permissions (rw-rw-r--)  
`set history = 100`                    ## Default number of history lines          
`set prompt = "[PrashanthK@%m %c4 ]"`  ## Prompt setting
 
**# Auto complete and display files/folders**

`set filec` <br>
`set autolist`

**# Basic Aliases**

`alias h        'history'` <br>
`alias c        'clear'` <br>
`alias ll       "ls -l"` <br>
`alias ls       "ls -F"` <br>
`alias rm       'rm -i'` <br>
`alias del      'rm -i'` <br>
`alias cp       'cp -i'` <br>
`alias mv       'mv -i'` <br>
 
**# GVIM Editor Settings**

`setenv EDITOR vim` <br>
`alias g   '/usr/bin/gvim'`
