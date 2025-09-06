### Creating Github on Linux VM
* Navigate to the web browser, and go to github.com  
* create a new repo, make sure it is public, and name it SYS-320

### Creating users and changing password 
* Create a user with a password  
``` sudo useradd -m -s /bin/bash leo && passwd leo ```   
* Add user to sudo group ``` sudo usermod -aG sudo leo ```   
* Change sudo's password ``` sudo passwd root ```  
* Change host name ``` sudo hostnamctl set-hostname chraplaVM ``` 
log out and log back in with your new user 

### Creating SSH Key 
* begin with ``` sudo -i ``` to make things easier
* next, generate the SSH key using rsa encryption ```ssh-keygen -t rsa -b 4096 "leo.chrapla@mymail.champlain.edu" ```  
* Press Enter to save it to the default location, and enter a password if you want  
  
### Add SSH key to agent and Github
* add your private key to the SSH-agent ``` ssh-add /root/.ssh/id_rsa.pub ```   
* Next, Print out your public key and copy it ``` cat /root/.ssh/id_rsa.pub ```  
* Copy everything to clipboard, and head over to your github. 
* on Github, go to settings > SSH and GPG Keys > click on new SSH Key > title "UbuntuAuthKey" > choose Authentication Key > click Add   
* Test SSH Connection to gitub with ``` ssh -T git@github.com ```  
* Install Git ``` apt-get intsall git ```   
* attempt to clone your repository with ``` git clone git@github.com:leochrapla/SYS-320.git ```
* it may say you are attempting to clone a empty repository, ignore this.  
* cd into SYS-320 ``` cd SYS-320 ```   
*  attempt to commit ``` git commit -m "upload test file" ```
* it will ask for you to identify yourself, put in the nessisary information.   
* run ``` git add .``` to add every new file   
* attempt commit again, then run ``` git push ```   
All done!   


