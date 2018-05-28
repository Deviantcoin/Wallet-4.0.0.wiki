## Part 1
# **Controller-Cold-Setup**

This is the advised Method to setup your Masternodes. The wallet containing the coins does not have to be exposed and can run on your local computer. It does not have to run all the time and you are not vulnerable to someone hacking your VPS because all he can do when he hacked your VPS is stop your MNs but not steal your coins!
Desktop Wallet Setup 
In the first steps the desktop wallet will be setup. This is the wallet you can run on your local PC. When the masternodes are connected, this wallet can be closed and the PC does not have to run in order for the masternodes to generate rewards.

We will create an address, private key and transaction for each masternode (MN in the following) and show the necessary steps for configuration.

***

* Open Console: Tools → Debug window

![1st Step](http://deviantcoin.io/gfx/g/1.png)

***

* Type “getaccountaddress MN1” and press Enter. This is the address your masternode will be affiliated to.

![2nd ](http://deviantcoin.io/gfx/g/2.png)


      You can view all created addresses under 'Receiving Addresses'
![](http://deviantcoin.io/gfx/g/3.png)


***

* Send exactly 5000 coins to the created MN address. 
![](http://deviantcoin.io/gfx/g/4.png)
_Click on “add recipient” to add lines so you can send to all nodes in one transaction._


***

* Now create (or open) the “masternode.conf” this file is located under %appdata%\Roaming\Deviant.

  [Make sure you have the right extension!](https://www.techadvisor.co.uk/how-to/software/how-show-or-hide-file-extensions-3341794/)

  We will now add a Line for each MN with the following Format:
 
    *Begin by entering and alias IP:port

    *Alias: The name of the MN receiving address (we named them MN1, MN2, …)

    *IP: The static IP of your server (If you don’t have one scroll down to find out where to get one!)

    *Port: A port the MN will connect to. The port is fixed to 7118 and you need a separate IP (VPS) for each running node!

![](http://deviantcoin.io/gfx/g/5.png)

   _You cannot have more than one node per IP make sure the port is 7118. If you don’t have a linux VPS by now please scroll down to “Get a Linux VPS first”_


***

* Next we get the “masternodeprivkey“.

   *Open debug console again, type “masternode genkey” and press enter.

![](http://deviantcoin.io/gfx/g/6.png)

    *Copy the output keys to the config.

![](http://deviantcoin.io/gfx/g/7.png) 
_The private keys are used for voting and identify you as the real owner so don’t share them_

***

* Next we will add txhash and outputindex. 
Go to the debug console again, type “masternode outputs” and press enter.
 
![](http://deviantcoin.io/gfx/g/19.png)

    *If you send the coins in one transaction the “txhash” will be the same. If you add a masternode later, another tuple 
     will be added. So every masternode has a unique pair of txhash and outputindex

    *Copy the information to the config file (Make sure you don’t forget the index!)

![](http://deviantcoin.io/gfx/g/20.png)

     _This is what your config should finally look like_



***

* Save the file and restart the wallet.

![](http://deviantcoin.io/gfx/g/8.png)

_Verify now that your MN are shown in the Masternodes tab. If they don’t appear press the “update”-Button below. It will say “Not in Masternode list” for now._


***

***
## Part 2

# **Getting a VPS**
 
For the cold wallets you first need a linux VPS. You can get very cheap ones for 5$ here: https://www.vultr.com/. These can run around 3 different MNs so you can use them for other coins too!  The more isolation you have the less likely you are hit big by a server outage so don’t put to many eggs in one basket.
After registration you get to the Dashboard. You have to do the first payment with something else then Bitcoin. After the first payment you can pay the servers in BTC.

* Deploy the server

![](http://deviantcoin.io/gfx/g/9.png)

_Hit the plus top right to add new instances_



***

![](http://deviantcoin.io/gfx/g/10.png)


***



*  Choose a region near you. It does not really matter.

    *As “Server Type” choose Ubuntu and klick 16.04 (Important don’t take 17.10!)

    *As Server Size choose the 5$ instance with 1GB Ram. If available you can choose the 2.50$ one if you only want to run 
     only one node on it.

    *Scroll down and give the node a name.

    *After that click “Deploy now” in the overview you should see this:
 
![](http://deviantcoin.io/gfx/g/11.png)


***

* Connect to the Server. 

    *You will need some SSH tool connect. I use “Royal-TS” to manage several connections at once. It’s a bit harder 
     getting used too but has real value.

    *To connect with “putty” a basic tool refer to [this link](https://mediatemple.net/community/products/dv/204404604/using-ssh-in-putty-)

    *You can find username (root) and password when you click on the newly created instance. The installation has to 
     finish before!

    *Note: pasting your clipboard is “right click”


***

***


## Part 3
# Automatic server installation and setup.

* Download and execute script on VPS:

      wget https://raw.githubusercontent.com/Realbityoda/Deviant/master/deviant_install.sh

      chmod 777 deviant_install.sh

      ./deviant_install.sh


![](http://deviantcoin.io/gfx/g/12.png)

_This process is interactive and takes several minutes._
_Enter y and press enter when you first setup the server. All dependencies and needed programs will be installed (takes ~10-30 minutes for compilation)_

***

![](http://deviantcoin.io/gfx/g/13.png)

_Enter the the servers IP address (199.247.18.186 in my case) This is the one you configured before and the IP address of the Linux server._

![](http://deviantcoin.io/gfx/g/14.png)

_Enter masternode key which you configured before in the desktop wallet_
***
**If you made an error when typing the interactive stuff: ctrl+c and restart the script!**
***

***


## Part 4
#  **Controlling the Masternode**

*  The script from the last step already started the daemon on VPS.

![](http://deviantcoin.io/gfx/g/15.png)

_To see if everything works type “Deviantd getinfo”_

_You can see the amount of blocks here. Wait till its fully synced till the next step_

***

* If sync is finished go to your desktop wallet and start MNs in the masternode tab (unlock wallet before).

![](http://deviantcoin.io/gfx/g/16.png)

![](http://deviantcoin.io/gfx/g/17.png)

_The status should be “Masternode is Running.” now. This is only an indicator that the network acknowledged it. Check below to see if its running on the MN wallets!_


***

* See if node is running: “Deviantd masternode status”

![](http://deviantcoin.io/gfx/g/18.png)

_If you see this status your node is successfully running and you can close the controller wallet! The not capable reason can be ignored. Its important you see status = 9_

_Any status that is not 9 means the node is NOT running correctly! If status is 9 you can ignore the error message there!_


***

***
## Part 5
# **Adding more Masternodes**

If you want to setup more masternodes just repeat all the steps. Remember that as the port is fixed to 7118 you will need another VPS instance for each node. On the GUI you can just repeat all the steps and add a new line into the masternode.conf. The controller wallet can hold any number of masternodes as its just a remote. The masternodes actually run in the wallets you setup on the linux instances!


***

***
## Part 6
# **Staking and Masternodes**

You can unlock your GUI wallet for staking if you want. This gives some extra rewards but the wallet has to run all the time for that to happen. If you don’t want additional staking rewards you can close the GUI wallet after the MNs are in a running state.


***

***

***
