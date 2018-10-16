**How To Install the Distro-Stable Version for Ubuntu**

       sudo apt-get update
       sudo apt-get install nodejs

**install npm**

       sudo apt-get install npm

**How To Install Using a PPA(personal package archive)**

       cd ~
       curl -sL https://deb.nodesource.com/setup_8.x -o nodesource_setup.sh

**You can inspect the contents of this script with nano (or your preferred text editor):**
     
       nano nodesource_setup.sh

**And run the script under sudo:**  

      sudo bash nodesource_setup.sh

**How To Install Using NVM**

       sudo apt-get update
       sudo apt-get install build-essential libssl-dev

**To find out the versions of Node.js that are available for installation, you can type:**

       nvm ls-remote

**As you can see, the newest LTS version at the time of this writing is v8.9.4. You can install that by typing**
        
       nvm install 8.9.4
       nvm use 8.9.4
       node -v

**If you wish to default one of the versions, you can type:**

      nvm alias default 8.9.4
      nvm use default

**Removing Node.js**

      sudo apt-get remove nodejs