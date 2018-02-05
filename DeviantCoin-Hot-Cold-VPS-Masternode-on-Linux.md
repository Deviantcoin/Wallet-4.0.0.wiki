**Preparation**

Get a VPS from a provider like DigitalOcean, Vultr, Linode, etc.
Recommended VPS size at least 1gb RAM

**Cold Wallet Setup Part 1**
1. Open your wallet on your desktop.
2. Go to receive, tap and create new address
3. Make sure you have a transaction of exactly 5000 DEV in your desktop cold wallet.
   You can collect coins to an address and send 5000 DEV to another address in your same wallet
4. Go to the "Tools" -> "Debug console"
5. Run the following command: masternode genkey
You should see a long key that looks like:
3HaYBVUCYjEMeeH1Y4sBGLALQZE1Yc1K64xiqgX37tGBDQL8Xg
This is your private key, keep it safe, do not share with anyone.
***
**VPS Setup**
1. Log into your VPS
2. Copy/paste these commands into the VPS and hit enter: (One Box At A Time)
* cd /home
* wget https://github.com/Deviantcoin/Wallet/raw/master/Deviantcoin\ \(Linux\)/Deviantd
* chmod 777 Deviantd
* ./Deviantd
you can see error message
_Error: To use Deviantd, you must set a rpcpassword in the configuration file: /root/.Deviant/Deviant.conf_
***
It is recommended you use the following random password: rpcuser=Deviantrpc rpcpassword=4AxX1hHnCGVrf3K3qbJLXtUpTn9bFaXXKo4vWms4Mqzn (you do not need to remember this password) The username and password MUST NOT be the same. If the file does not exist, create it with owner-readable-only file permissions. It is also recommended to set alertnotify so you are notified of problems; for example: alertnotify=echo %s | mail -s "Deviant Alert" admin@foo.com
_This is negligible_
* Go on to nano ~/.Deviant/Deviant.conf
_copy and paste with your info!_

* daemon=1
* rpcuser=anythingyouwant
* rpcpassword=anythingyouwant
* rpcallowip=127.0.0.1
* port=7118
* masternode=1
* server=1
* listen=1
* masternodeaddr=VPS_IP_AADRESS:7118
* masternodeprivkey=PRIVATE_KEY
CTRL X to save it. Y for yes, then ENTER.
* ./Deviant -daemon

***
**You are set!!**
***
***
**Cold Wallet Setup Part 2**
* Go to your window wallet
* Go to "Tools" -> "Debug console"
* Run the following command: "masternode outputs"
 _You should see output like the following if you have a transaction with exactly 5000 DEV:_
* _{
    "12345678xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx": "0"
}*_
The value on the left is your txid and the right is the vout
Go to masternode tap -> My masternode
Click Create
Fill the information
allias: any name
address: VPS_IP:7118
privkey: mnprivatekey
txhash: txid
output index: vout (0 or 1)

Click update
Click start

Done
Check your ip is listed on http://explorer.deviantcoin.io:3001/masternode
***
