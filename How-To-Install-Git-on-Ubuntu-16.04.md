**Install Git with Apt**

    sudo apt-get update
    sudo apt-get install git

**How To Install Git from Source**

    sudo apt-get update
    sudo apt-get install build-essential libssl-dev libcurl4-gnutls-dev libexpat1-dev gettext unzip

**After you have installed the necessary dependencies, you can go ahead and get the version of git you want by visiting the git project's mirror on GitHub.**

   ![](https://assets.digitalocean.com/articles/git_install_1604/change_branch.png)

Next, on the right side of the page, right-click the Download ZIP button and copy the link address.

     wget https://github.com/git/git/archive/v2.8.1.zip -O git.zip

**Unzip the file that you downloaded and move into the resulting directory by typing:**
   
     unzip git.zip
     cd git-*

**Now, you can make the package and install it by typing these two commands:**

     make prefix=/usr/local all
     sudo make prefix=/usr/local install

**Now you can clone repository**

     git clone https://github.com/git/git.git

**How To Set Up Git**

     git config --global user.name "Your Name"
     git config --global user.email "youremail@domain.com"

**We can see all of the configuration**

     git config --list


