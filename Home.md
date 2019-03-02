# Zelnodes-setup-CLI
### How to setup zelnodes on linux using cli

***

For clear ubuntu 16 (both Zelnode and Control)

### We highly recommend to follow these instructions how to make ssh key pairs and create new sudo user. Use the new sudo user for installation, management and running the zelnodes.

https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-16-04

### and how to make a firewall setup:

https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-with-ufw-on-ubuntu-16-04

***
 First build and run on Control (after the installation follow the exact same instructions for your Zelnode steps 1-9):

    1. sudo apt-get update && apt-get upgrade -y

 Copy these separate lines
 
    2. sudo apt-get install build-essential pkg-config libc6-dev m4 g++-multilib
       sudo apt-get install autoconf libtool ncurses-dev unzip git python python-zmq
       sudo apt-get install zlib1g-dev wget curl bsdmainutils automake

    3. git clone https://github.com/zelcash/zelcash.git
    4. cd zelcash

    5. ./zcutil/build.sh -j$(nproc)

    5. mkdir ~/.zelcash
    echo "rpcuser=username" >> ~/.zelcash/zelcash.conf
    echo "rpcpassword=head -c 32 /dev/urandom | base64" >> ~/.zelcash/zelcash.conf
    echo "rpcallowip=127.0.0.1" >> ~/.zelcash/zelcash.conf
    echo "addnode=explorer.zel.cash" >> ~/.zelcash/zelcash.conf
    echo "addnode=explorer.zel.zelcore.io" >> ~/.zelcash/zelcash.conf
    echo "addnode=node.zel.cash" >> ~/.zelcash/zelcash.conf
    echo "addnode=explorer.zel.cash" >> ~/.zelcash/zelcash.conf
    echo "addnode=explorer2.zel.cash" >> ~/.zelcash/zelcash.conf
    echo "addnode=explorer.zelcash.online" >> ~/.zelcash/zelcash.conf
    echo "addnode=node-eu.zelcash.com" >> ~/.zelcash/zelcash.conf
    echo "addnode=node-uk.zelcash.com" >> ~/.zelcash/zelcash.conf
    echo "addnode=node-asia.zelcash.com" >> ~/.zelcash/zelcash.conf
    echo "listen=1" >> ~/.zelcash/zelcash.conf
    echo "server=1" >> ~/.zelcash/zelcash.conf
    echo "daemon=1" >> ~/.zelcash/zelcash.conf
    echo "logtimestamps=1" >> ~/.zelcash/zelcash.conf
    echo "txindex=1" >> ~/.zelcash/zelcash.conf

    7. ./zcutil/fetch-params.sh

At this time , we ll use the bootstrap , for 
accelerating dramatically the syncing time(you can find the latest
file on this site https://github.com/zelcash/zelcash/wiki/Bootstrap-for-ZelNodes):
    
    i. wget https://zelcore.io/zelcashbootstraptxindex.zip
    ii. unzip zelcashbootstraptxindex.zip -d ~/.zelcash
    
    8. ./src/zelcashd 

Allow the daemon time to sync.

    9. ./src/zelcash-cli stop

***
### Make sure that every time you change a file, daemon is NOT running
Use

      ./zelcashd

for starting daemon and

     ./zelcash-cli stop

for stopping the daemon

***
## Skip steps 10-16 if you prefer zelmate or zelcore as control wallet

## For setup using cli as control wallet,follow 10-16
### On your control wallet run on a new terminal:

    10.  cd zelcash
    11.  ./src/zelcash-cli createzelnodekey

make sure you store this key
Then:
    
    12.  ./src/zelcash-cli getnewaddress

Transfer your collateral for your desired tier of ZelNode to the address generated in Step 2.
Send the exact ammount of zel(eg 10k,25k or100k). Triple check the receiving address. We cannot help you if you transfer funds to the wrong address. in that phase you should be able to use the swing wallet gui for making txs. Once your transfer is confirmed (check the address at ZelCash Explorer, needs 2 confirmations minimum
Run    
    13. ./src/zelcash-cli getzelnodeoutputs
this is the txid, store it
(make sure you copy every digit because there is an extra digit in the end).

Use your control wallet to run the command -new terminal:
    14. sudo nano ~/.zelcash/zelnode.conf

Using the arrows move below the last line and Now copy/paste this command to your last open terminal(using ctrl+shft+v to paste to terminal):

     ZelNode1 168.104.100.190:16125 1234567890H9sA5ArE5Y9rrrrgAfRtKLYUp 13c385119f135c215a2bef7de37b534f1ac27f4d0f23c105d8ee431f9b797105 0

adding ZelNode details from Steps 11 and 14. 
* [ZelnodeName] [ZelNode IP address:port] [priv key from Step 11] [ZelNode output from Step 14] [Tx output digit from Step14]

There are spaces between the brackets. Call your [ZelnodeName] anything you want.

   15.  press [ctrl+x, y, enter ]to save and exit

***

## On your control wallet, run: 
   
   16. sudo nano ~/.zelcash/zelcash.conf

same as 14 and 15 use the arrow to go down and copy/paste: 

    rpcuser=type an random long username 
    rpcpassword=type a long pass 
    rpcallowip=127.0.0.1 server=1 
    daemon=1 
    txindex=1 
    logtimestamps=1 
    maxconnections=256

* press ctrl+x, y, enter to save and exit

***

## On the vps server assuming that we built and run the zelcashd use the command 

    17. ./src/zelcash-cli stop
Continue with,

    18. sudo apt-get install nano

    19. sudo nano ~/.zelcash/zelcash.conf

using the arrow move below the last line and copy/paste this:

    20. zelnode=1 
    zelnodeprivkey=your key from step 1
    externalip=your server/vps ip 
    bind=your server/vps ip

Save and close the file, .
Launch daemon again:

    21. ./src/zelcashd 

***

Next step is to install sysbenchmark as a 
requirement for running the zeldaemon properly on zelnode

    22. curl -s https://packagecloud.io/install/repositories/akopytov/sysbench/script.deb.sh | sudo bash
    sudo apt install sysbench

***
## On the control wallet, run the command 

   
      23. ./src/zelcash-cli startzelnode alias false [ZelnodeName].

***

If everything was successful, you should see:

"overall": "Successfully started 1 zelnodes, failed to start 0, total 1",

"detail":[{

"alias": [ZelNode Name],

"result": "success",

"error": ""

}]

***

## On the ZelNode daemon, run the command 

    24.  ./src/zelcash-cli startzelnode local false

or

    25.  ./src/zelcash-cli getzelnodestatus
You should see a successful response.

***

# How to update zelcash
 
### Make sure that daemon is NOT running

    1. echo 'deb https://zelcash.github.io/aptrepo/ all main' | sudo tee --append /etc/apt/sources.list.d       /zelcash.list
    gpg --keyserver keyserver.ubuntu.com --recv 4B69CA27A986265D
    gpg --export 4B69CA27A986265D | sudo apt-key add -

    2. sudo apt-get update
    sudo apt-get install zelcash

    3. rm -f ~/zelcash/src/zelcashd
    rm -f ~/zelcash/src/zelcash-cli

    4. cp /usr/local/bin/zelcash-cli ~/zelcash/src/
    cp /usr/local/bin/zelcashd ~/zelcash/src/