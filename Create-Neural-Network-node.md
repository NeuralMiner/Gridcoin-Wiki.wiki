<h3>

`Gridcoin Neural Network Nodes Setup - Linux Server`

</h3>

Neural Network Nodes  
  
Created: 11-30-2017 By: Rob Halford  
  
This guide is for a single neural network node, on an Ubuntu 16.04 64bit
server, hosted by Vultr.com and will be controlled from the wallet on
your local computer.  
  
If you do not already have one, get an account at Vultr.com. Choose a
Location, Ubuntu 16.04 x64, 25 GB SSD (currently $5/month) with 1 CPU,
1024MB Memory and 1000GB bandwidth.  
  
Install the Linux wallet.  
  
After you have started your Neural Network Node on Linux, you will need
to go through some initial setup.

  
  

First the basic requirements:

<li>

250,000 GRC (ESCROW\_REQUIREMENT\_AMOUNT)

<li>

A home computer (Your everyday computer) - This is called the Controller
Wallet

<li>

Neural Network Node Node (The computer that will be on 24/7 on the
rented server with the public IP)

<li>

A unique IP address for EACH Neural Network Node

<li>

(For security reasons, you’re going to need a different IP for each
neural-network node you plan to host)

The basic reasoning for these requirements is that, you get to keep your
GRC in your local wallet, and host your Neural Network Node remotely,
securely.

</ul>

For this guide, the home computer’s wallet will be referred to as the
**CONTROLLER WALLET**, and the Neural Network Node node wallet as the
**Neural Network Node Wallet**.

Storing escrow funds on a Neural Network Node wallet is not recommended
(this is called a HOT Neural Network Node). Storing escrow funds on the
controller wallet is called a COLD Neural Network Node.

I will also be simulating the install using a Ubuntu server using the
command line. If you're using Gridcoind, all commands should be
proceeded by ./Gridcoin-cli

1\) Using the Neural Network Node WALLET: Enter this command:

    masternode genkey

Log the private key in notepad as your "Neural Network Node PRIVATE
KEY".

2\) Using the 'CONTROLLER Wallet', enter the debug console. Type the
following commands:

``` 


      getaccountaddress [NEURAL_ALIAS]
  
```

`    (BTW, Neural Alias is just a very short ID for your neural node only known by the controller wallet.`

So neural\_alias 1 might be MN1. NeuralNode 2 might be MN2. Keep it
short, simple, uppercase, and without spaces. (Otherwise, you will ruin
your masternode.conf file \!).

<b> Record the GRC Address that is emitted from the above command in
notepad as ESCROW\_ADDRESS).</b>

Next, send some escrow funds to the new escrow address you created in
the above step; this escrow is used by Neural Network Node to provide
cool services to users, such as instantsend and retirement account
trading:

``` 
      sendtoaddress <ESCROW_ADDRESS> ESCROW_REQUIREMENT
```

(Record the output of this command in notepad as ESCROW\_TXID). Then
type
this:

``` 
      masternode outputs
```

`    (Record the output of this command in notepad as ESCROW_TXID and ESCROW_VOUT).`

2\) Still on the CONTROLLER WALLET computer, go into the GRC app-data
directory, by default in Windows it is: %Appdata%/Gridcoincore (or \~ on
linux):

Find masternode.conf and add the following line to it: (\*\*\* NOTE: For
TestNet, you must modify testnet3\\masternode.conf \*\*\*):

``` 

[Neural Network Node_ALIAS] SPACE [Neural Network Node_PUBLIC_IP:32749] SPACE [Neural Network Node_PRIVATE_KEY] SPACE [ESCROW_TXID] SPACE [ESCROW_VOUT]
```

Example: MN\_ALIAS 1.2.3.4:32749 Neural Network Node\_PRIVKEY TXID 1

3\) Still on the controller wallet computer, open the Gridcoin.conf -
find it or use the edit config file in client under tools
%appdata%\\Gridcoincore\\Gridcoinconf file:

  - rpcuser=long random username
  - rpcpassword=longer random password (special characters in rpcuser
    and/or rpcpassword have caused issues in Dash masternodes, use
    alphanumeric characters only)
  - rpcallowip=127.0.0.1
  - rpcport=32750
  - listen=0
  - server=1
  - daemon=1
  - logtimestamps=1
  - maxconnections=256

Save it, close and restart the wallet

4\) Now on the Neural Network Node WALLET, open Gridcoin.conf from
(Linux: \~/.Gridcoincore).

Add:

  - rpcuser=long random username
  - rpcpassword=longer random password
  - rpcallowip=127.0.0.1
  - rpcport=32750
  - listen=1
  - server=1
  - daemon=1
  - logtimestamps=1
  - externalip=Neural Network Node\_PUBLIC\_IP:32749 (if this doesn't
    work, try just IP without :32749 and restart)
  - maxconnections=256
  - masternode=1
  - masternodeprivkey=Neural Network Node\_PRIVATE\_KEY

Make sure to replace rpcuser and rpcpassword with your own.

5\) Close and restart this Neural Network Node node.  
  

6\) Now, you need to do this from the Controller Wallet computer:

`(make sure wallet is unlocked)`

``` 

masternode start-alias Neural_Network_Node_ALIAS
```

If you did it right you will see:

overall: Successfully started 1 masternode, failed to start0

status:  
alias: Neural\_Network\_Name result:successful  
  

7\) Use the following command to check status:

masternode status

You should see something like:

    {
      “vin” : “CTxIn(COutPoint(masternode output, index), scriptSig=)”,
      “service” : “ip:32749”, "pubkey” : “masternode address"
    }

Next, the Neural Network Node needs POSE-Bulldog running, so that your
node can broadcast Proof-of-service to the network and create
superblocks.

Please follow these instructions from the Neural Network Node linux node
terminal:

    sudo apt update
    sudo apt install git python-virtualenv virtualenv
    cd ~/.Gridcoincore
    git clone https://github.com/Gridcoin/bulldog.git
    cd bulldog
    virtualenv venv
    venv/bin/pip install -r requirements.txt

In the next step, modify bulldog.conf to point the bulldog at either
test or prod. (\#network=mainnet or \#network=testnet). To run bulldog
against testnet, ensure a pound exists in front of \#network=mainnet,
and uncomment the \# symbol in front of network=testnet.

    nano bulldog.conf

To test bulldog, run the bulldog python program like this, and ensure it
outputs nothing (that means there are no errors and it works):

    venv/bin/python bin/bulldog.py

Next, you will want to install bulldog in the cron so it runs every 5
minutes. This way, whether Gridcoind is rebooted, or regardless of the
status of our superblocks, bulldog will keep reporting the status of
your Neural Network Node to the network:

Install bulldog in cron:

    crontab -e

Add this
    line:

    * * * * * cd ~/.gridcoincore/bulldog && ./venv/bin/python bin/bulldog.py >/dev/null 2>&1

NOTE: To run Gridcoin daemon in testnet mode: ./gridcoind -testnet

Next, to set up the firewall (this keeps your node from being attacked,
and locks down most of the ports except the necessary ports).

Note that port 32749 is gridcoin-prod, while 32748 is gridcoin-testnet.

SSH is opened to allow you to access the Neural Network Node via SSH for
administration.

Port 137, 138, 139, and 445 are the Samba ports.

This is only necessary if you want to share files between an SMB
fileshare and your controller wallet.

Please remove that step if you do not want to use Samba.

Firewall:

<li>

apt-get update

</li>

<li>

apt-get install ufw

</li>

<li>

ufw allow ssh/tcp

</li>

<li>

ufw limit ssh/tcp

</li>

<li>

ufw allow 32749/tcp

</li>

<li>

ufw allow 32748/tcp

</li>

<li>

ufw logging on

</li>

<li>

The following is for Samba:

<li>

ufw allow 137/udp

</li>

<li>

ufw allow 138/udp

</li>

<li>

ufw allow 139/tcp

</li>

<li>

ufw allow 445/tcp

</li>

<li>

End of Samba Section

<li>

ufw enable

</li>

<li>

ufw status

</li>

</ul>

<h2>

FAQ:

</h2>

<b>QUESTION: Are we sending coins to ourself?</b>

\-\> It is OK to send the balance to yourself or from another node (I
tested both). The important thing is to make the amount exactly the
escrow requirement, and dont click instant send or any other options.

If you are creating a Hot wallet (IE funds live on the masternode) you
would send the escrow requirement to the neural wallet. Now that we know
cold wallets work, the recommended way is to send the funds To the cold
wallet (IE the home controller wallet).

<b>QUESTION: Which node is the Neural Network Node?</b>

\-\> The Neural Network Node is the node running at the hosting company
with the static IP.

<b>QUESTION: Does the Neural-Node actually hold coins?</b> -\> In a Hot
neural node, the neural node holds the coins, otherwise the neural
wallet is empty. Gridcoin puts a lock on the escrow when the neural node
starts.

<b>QUESTION: Is there a certain label that should be used for
getaccountaddress?</b>

One pitfall I noticed is if you use the same label more than once
sometimes I get a new address. I would recommend something short such as
"MN1". To ensure its only in the book once, click Receiving addresses
and if it is already there as MN1, copy it to clipboard.

<b>QUESTION: How to deal with fees when sending? Does amount have to be
500,000 exactly?</b>

Fees are OK as long as you dont click the checkbox to Subtract fees.
Fees are stored in a different vector, so the vout is still 500,000.

<b>QUESTION: What IP address goes in this part of the config?
"externalip=your\_public\_ip"</b>

\-\> When you rent your VM, and click into its hosted properties, you
should see a public IP. You should copy that and make it like this:
externalip=your\_neural\_node\_public\_ip NOTE: This is only required on
the Neural Network Node side, not on the controller wallet side.

<b>QUESTION: What are these config settings doing? Can the Home Wallet
now control the Linux Wallet? or reverse of that?</b>

\-\> These config settings only allow the home controller wallet to
start and stop the neural\_node. The settings allow you to run a cold
neural node, to safeguard your GRC escrow (to prevent vultr host from
stealing it). When a neural node need restarted, it is easy for the home
computer controller wallet to start the neural node again.

<b>

<b>QUESTION: Where does bulldog fit in the process? What is bulldog?
what is it doing?</b> -\> Bulldog implements proof of service and allows
nodes to verify each others online status, and implements the ability
for BOINC payments to become superblocks.

<b>Bulldog error: Cannot connect to Gridcoind. Please ensure Gridcoind
is running and the JSONRPC port is open to bulldog. STUCK: What am I
doing wrong here? </b> -\> In this case I would go to the neural\_node
and edit the Gridcoin.conf, and ensure rpcallowip=127.0.0.1 is set. Also
check to make sure bulldog.conf has testnet uncommented and prod
commented.
