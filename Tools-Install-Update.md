**GVIM**  
%% _Remove default vim-gnome_   
`sudo apt-get -y remove vim-gnome`  
%% _install GTK gvim_  
`sudo apt-get install vim-gtk`  

**FIREFOX**  
`sudo apt-get update`  
`sudo apt-get install firefox firefox-locale-en`  

**STICKY NOTES**  
`sudo add-apt-repository ppa:umang/indicator-stickynotes`  
`sudo apt-get update`  
`sudo apt-get install indicator-stickynotes`  

[**TIGHT VNC**](https://knowledgelayer.softlayer.com/learning/tightvnc-server-ubuntu-1604)   
`sudo apt-get update`  
`sudo apt-get install xfce4 xfce4-goodies tightvncserver`  

% _display full screen and keyboard problem in tightvnc_  
Add line 'Vncviewer*grabKeyboard: true' in .Xresources file in home area  

**REAL VNC VIEWER**  
% _remove tightvnc viewer first_  
`sudo apt-get -y remove xtightvncviewer`  

% _download from realvnc website_  
`tar -xvf VNC-6.0.2-Linux-x64-DEB.tar.gz`  
`sudo dpkg -i VNC-Viewer-6.0.2-Linux-x64.deb`  

% _If not able to login to vncservers check if router is restricting connections_  

**OCTAVE**  
`sudo apt-add-repository ppa:octave/stable`  
`sudo apt-get update`  
`sudo apt-get install octave`  
% _Communications package_  
`sudo apt-get install octave-communications`  
% _Image Processing package_  
`sudo apt-get install octave-image`  

**TERMINATOR**  
`sudo apt-get update`  
`sudo apt-get install terminator`  

**TKDIFF**  
`sudo apt-get update`  
`sudo apt-get install tkdiff`  

**MELD**  
`sudo apt-get update`  
`sudo apt-get install meld`  
