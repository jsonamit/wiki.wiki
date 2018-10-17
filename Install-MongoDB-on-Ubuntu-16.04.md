**Installing and Verifying MongoDB**

     sudo apt-get update
     sudo apt-get install -y mongodb-org

**start MongoDB with systemctl.**

     sudo systemctl start mongod

**You can also use systemctl to check that the service has started properly.**

     sudo systemctl status mongod

**enable and disable automatically starting MongoDB when the system starts and shutdown.**

    sudo systemctl enable mongod
    sudo systemctl stop mongod

**Adjusting the Firewall**

    sudo ufw allow from your_other_server_ip/32 to any port 27017

**You can verify the change in firewall settings with ufw.**

    sudo ufw status

**Other way to install mongodb**

    sudo apt-get install mongodb
    sudo apt-get update

**Check the mongodb service start**

    sudo service mongodb start
