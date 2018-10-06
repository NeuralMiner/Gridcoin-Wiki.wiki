Enter RPC commands in the console visible at menu help - debug window -
console. In windows debug console you can type commands from below to
get textual answers. Assuming you are running the daemon, typing
gridcoinresearchd COMMAND may do the trick.

## Help Commands

  - list help
      - Displays help on various available list commands

<!-- end list -->

  - execute help
      - Displays help on various available execute commands

## Project / Network Information

  - list projects
      - This command will list all the BOINC projects that are available
        and valid for Gridcoin Magnitude and PoR (White-Listed
        Projects).
      - Consult <http://boinc.berkeley.edu/projects.php> if the output
        from 'list projects' contains some non-verified (information NOT
        researched and confirmed) BOINC projects.

<!-- end list -->

  - list network
      - Gets the current BOINC projects list and network magnitude (sums
        of every valid CPIDs magnitude)
      - With this command you can see if network averages are
        increasing/decreasing for a single project. E.g.: if Avg RAC is
        increasing for a project, it will drop your mag over time as
        competition heats up for that particular project.

<!-- end list -->

  - list magnitude
      - List magnitude (and more) for every CPID the network knows.
      - Here is the list of info shown for every CPID:
          - CPID
          - Magnitude
          - Payment Magnitude
          - Payment Timespan (Days)
          - Magnitude Accuracy
          - Long Term Owed (14 day projection)
          - Long Term Daily Owed (1 day projection)
          - Payments
          - InterestPayments
          - Last Payment Time
          - Current Daily Projection
          - Next Expected Payment
          - Avg Daily Payments

## CPID Related

  - list cpids
      - Shows ALL the BOINC projects you have contributed to, even ones
        that are no longer valid

<!-- end list -->

  - list validcpids
      - Shows ONLY your BOINC projects that are valid, in order to
        filter down the report to valid cpid projects with Verified RAC
        \> 100 and Verified Team = Gridcoin

<!-- end list -->

  - list explainmagnitude
      - This command breaks down how your CPID's magnitude is
        calculated.

<!-- end list -->

  - list rsa
      - "list rsa" = "list mymagnitude"
  - list mymagnitude
      - The list rsa / list mymagnitude commands looks at the last 1440
        blocks in the chain and reports the total payments for your
        CPID. So that is where "Payments:" come from and THAT is why it
        changes.
      - Long Term Owed: The projected amount of your magnitude \* mag
        multipler \* 14.
          - This changes as time goes on as your mag gets to be higher
            accuracy with us (we used weighted square of time to
            determine your mag). The numbers in the RSA are consensus
            numbers for your CPID, with more weight placed on the most
            recent verified mag by the node.
          - long\_term\_owed = payment\_timespan \*
            Cap(research\_magnitude\*GetMagnitudeMultiplier(locktime),
            GetMaximumBoincSubsidy(locktime));
      - Payment Magnitude Entry: This is only useful if you have a
        Magnitude \> Maxblocksubsidy\*.90 (IE 1800 today). This shows
        your adjusted lederstrumpf magnitude used in payment
        calculations.
      - Accuracy: That should be the amount of blocks in the chain for
        this CPID.
      - Last Payment Time: The last time the CPID was paid PoR in a
        block.
      - Long Term Owed (14 days) is what you would earn if all things
        remain the same, i.e. magnitude, etc. It's a guesstimate, as
        nothing remains totally constant.
      - Next Expected Payment is usually half of your total owed up to
        the daily maximum of 400GRC, in order to break up payments
        across blocks.

<!-- end list -->

  - list rsaweight
      - retrieve "RSA Weight", "Remote Magnitude", "RSA Owed"

<!-- end list -->

  - list magnitudecsv
      - Creates a magnitude report CSV in
        %appdata%\\GridcoinResearch\\Reports or
        \~/.GridcoinResearch/Reports/

<!-- end list -->

  - execute resetcpids
      - Gridcoin will reload CPIDs from the local BOINC client. If any
        new projects are detected, they will then be looked up in the
        Netsoft XML. This happens automatically after about 25 minutes,
        but this can speed up the process.

## Staking

  - reservebalance true AMOUNT
      - By default your client will try to stake with all available
        coins that have matured for 16 hours in your wallet.
      - This command allows you to reserve a set amount of coins that do
        not stake and are therefore always available for spending.
      - `Example: reservebalance true 455`

<!-- end list -->

  - getstakinginfo
      - "getstakinginfo" = "getmininginfo"
  - getmininginfo
      - Lists Information on the current block, mining settings, and
        network difficulty.
      - Documentation of Stake Miner and "getmininginfo"
            explanation.
          - <https://github.com/gridcoin/Gridcoin-Research/blob/master/doc/stake-miner.txt>

## Network/Peer Information

  - getinfo
      - Information about the current wallet version, balance and
        network state.

<!-- end list -->

  - getpeerinfo
      - Lists connected peers and their block heights.

## Block/Transaction Information

  - getblockhash <blockID>
      - Returns a hash to identify the specific block. This can be used
        to determine whether you are on the same fork as someone else.

<!-- end list -->

  - getblockbynumber \[blockID\]
      - Returns information related to the specified block

<!-- end list -->

  - getbalance
      - Displays the total balance of the loaded wallet.

<!-- end list -->

  - getreceivedbyaddress
      - Displays the total number of coins received by a Gridcoin
        address.

<!-- end list -->

  - listtransactions
      - Displays all transactions associated with the loaded wallet.

<!-- end list -->

  - createrawtransaction \[{"txid":txid,"vout":n},...\]
    {address:amount,...}
      - Create a raw transaction using specified inputs

<!-- end list -->

  - signrawtransaction <hex string>
    \[{"txid":txid,"vout":n,"scriptPubKey":hex},...\]
    \[<privatekey1>,...\] \[sighashtype="ALL"\]
      - Sign a raw transaction

## Wallet Related

  - checkwallet
      - Checks wallet for corruption.

<!-- end list -->

  - repairwallet
      - Attempts to repair a corrupted wallet if corruption is detected.

<!-- end list -->

  - walletpassphrase YOURPASSWORD TIMEOUT true
      - Unlock encrypted wallet for staking only

## Halt / Reboot

  - stop
      - Terminate the Gridcoin client.

<!-- end list -->

  - execute reboot
      - Reboots the Gridcoin client.

## Disable Windows Error Reporting

  - execute DISABLE\_WINDOWS\_ERROR\_REPORTING
      - Optional feature for windows users : Suppress Windows Error
        Reporting Dialog : to set this key execute this command from the
        rpc. This means that when an app crashes on the node, you will
        not receive the Windows Error Reporting Dialog - Would you like
        to check the internet for solutions or Debug this program? The
        program will just end.
      - Note: Crash dumps will still be created and stored in the
        standard location if you set this key.
      - This feature was requested August/September 2014 in testnet -
        its not really needed with a stable client, but may be useful
        when we go back to testnet.

## gridcoinresearchd commands

<table>
<thead>
<tr class="header">
<th><p>Command</p></th>
<th><p>Parameters</p></th>
<th><p>Description</p></th>
<th><p>Requires unlocked wallet?</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>addmultisigaddress</p></td>
<td><p><nrequired> &lt;'[&quot;key&quot;,&quot;key&quot;]'&gt; [account]</p></td>
<td><p>Add a nrequired-to-sign multisignature address to the wallet. Each key is a Gridcoin address or hex-encoded public key. If [account] is specified, assign address to [account]. Returns a string containing the address.</p></td>
<td><p>N</p></td>
</tr>
<tr class="even">
<td><p>addnode</p></td>
<td><p><node> <add/remove/onetry></p></td>
<td><p>Attempts add or remove <node> from the <a href="List_of_Addnodes" title="wikilink">addnode</a> list or try a connection to <node> once.</p></td>
<td><p>N</p></td>
</tr>
<tr class="odd">
<td><p>backupwallet</p></td>
<td><p><destination></p></td>
<td><p>Safely copies wallet.dat to destination, which can be a directory or a path with filename.</p></td>
<td><p>N</p></td>
</tr>
<tr class="even">
<td><p>createmultisig</p></td>
<td><p><nrequired> &lt;'[&quot;key,&quot;key&quot;]'&gt;</p></td>
<td><p>Creates a multi-signature address and returns a json object</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>createrawtransaction</p></td>
<td><p>[{&quot;txid&quot;:txid,&quot;vout&quot;:n},...] {address:amount,...}</p></td>
<td><p>Creates a <a href="Raw_Transactions" title="wikilink">raw transaction</a> spending given inputs.</p></td>
<td><p>N</p></td>
</tr>
<tr class="even">
<td><p>decoderawtransaction</p></td>
<td><p><hex string></p></td>
<td><p>Produces a human-readable JSON object for a <a href="Raw_Transactions" title="wikilink">raw transaction</a>.</p></td>
<td><p>N</p></td>
</tr>
<tr class="odd">
<td><p>dumpprivkey</p></td>
<td><p><Gridcoinaddress></p></td>
<td><p>Reveals the private key corresponding to <Gridcoinaddress></p></td>
<td><p>Y</p></td>
</tr>
<tr class="even">
<td><p>encryptwallet</p></td>
<td><p><passphrase></p></td>
<td><p>Encrypts the wallet with <passphrase>.</p></td>
<td><p>N</p></td>
</tr>
<tr class="odd">
<td><p>getaddednodeinfo</p></td>
<td><p><dns> [node]</p></td>
<td><p>Returns information about the given added node, or all added nodes (note that onetry addnodes are not listed here) If dns is false, only a list of added nodes will be provided, otherwise connected information will also be available.</p></td>
<td><p>N</p></td>
</tr>
<tr class="even">
<td><p>getbalance</p></td>
<td><p>[account] [minconf=1]</p></td>
<td><p>If [account] is not specified, returns the server's total available balance.<br />
If [account] is specified, returns the balance in the account.</p></td>
<td><p>N</p></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>getblock</p></td>
<td><p><hash></p></td>
<td><p>Returns information about the block with the given hash.</p></td>
<td><p>N</p></td>
</tr>
<tr class="odd">
<td><p>getblockcount</p></td>
<td></td>
<td><p>Returns the number of blocks in the longest block chain.</p></td>
<td><p>N</p></td>
</tr>
<tr class="even">
<td><p>getblockhash</p></td>
<td><p><index></p></td>
<td><p>Returns hash of block in best-block-chain at <index></p></td>
<td><p>N</p></td>
</tr>
<tr class="odd">
<td><p>getconnectioncount</p></td>
<td></td>
<td><p>Returns the number of connections to other nodes.</p></td>
<td><p>N</p></td>
</tr>
<tr class="even">
<td><p>getdifficulty</p></td>
<td></td>
<td><p>Returns the proof-of-work difficulty as a multiple of the minimum difficulty.</p></td>
<td><p>N</p></td>
</tr>
<tr class="odd">
<td><p>getinfo</p></td>
<td></td>
<td><p>Returns an object containing various state info.</p></td>
<td><p>N</p></td>
</tr>
<tr class="even">
<td><p>getmininginfo</p></td>
<td></td>
<td><p>Returns an object containing mining-related information: blocks currentblocksize currentblocktx difficulty stakeweight stakeinterest testnet Mininginfo</p></td>
<td><p>N</p></td>
</tr>
<tr class="odd">
<td><p>getnewaddress</p></td>
<td><p>[account]</p></td>
<td><p>Returns a new Gridcoin address for receiving payments. If [account] is specified payments received with the address will be credited to [account].</p></td>
<td><p>N</p></td>
</tr>
<tr class="even">
<td><p>getpeerinfo</p></td>
<td></td>
<td><p>Returns data about each connected node.</p></td>
<td><p>N</p></td>
</tr>
<tr class="odd">
<td><p>getrawchangeaddress</p></td>
<td><p>[account]</p></td>
<td><p>Returns a new Gridcoin address, for receiving change. This is for use with raw transactions, NOT normal use.</p></td>
<td><p>N</p></td>
</tr>
<tr class="even">
<td><p>getrawmempool</p></td>
<td></td>
<td><p>Returns all transaction ids in memory pool</p></td>
<td><p>N</p></td>
</tr>
<tr class="odd">
<td><p>getrawtransaction</p></td>
<td><p><txid> [verbose=0]</p></td>
<td><p>Returns <a href="Raw_Transactions" title="wikilink">raw transaction</a> representation for given transaction id.</p></td>
<td><p>N</p></td>
</tr>
<tr class="even">
<td><p>getreceivedbyaccount</p></td>
<td><p>[account] [minconf=1]</p></td>
<td><p>Returns the total amount received by addresses with [account] in transactions with at least [minconf] confirmations. If [account] not provided return will include all transactions to all accounts. (version 0.3.24)</p></td>
<td><p>N</p></td>
</tr>
<tr class="odd">
<td><p>getreceivedbyaddress</p></td>
<td><p><Gridcoinaddress> [minconf=1]</p></td>
<td><p>Returns the amount received by <Gridcoinaddress> in transactions with at least [minconf] confirmations. It correctly handles the case where someone has sent to the address in multiple transactions. Keep in mind that addresses are only ever used for receiving transactions. Works only for addresses in the local wallet, external addresses will always show 0.</p></td>
<td><p>N</p></td>
</tr>
<tr class="even">
<td><p>gettransaction</p></td>
<td><p><txid></p></td>
<td><p>Returns an object about the given transaction containing:</p>
<ul>
<li>&quot;amount&quot; : total amount of the transaction</li>
<li>&quot;confirmations&quot; : number of confirmations of the transaction</li>
<li>&quot;txid&quot; : the transaction ID</li>
<li>&quot;time&quot; : time associated with the transaction[1].</li>
<li>&quot;details&quot; - An array of objects containing:
<ul>
<li>&quot;address&quot;</li>
<li>&quot;category&quot;</li>
<li>&quot;amount&quot;</li>
<li>&quot;fee&quot;</li>
</ul></li>
</ul></td>
<td><p>N</p></td>
</tr>
<tr class="odd">
<td><p>gettxout</p></td>
<td><p><txid> <n> [includemempool=true]</p></td>
<td><p>Returns details about an unspent transaction output (UTXO)</p></td>
<td><p>N</p></td>
</tr>
<tr class="even">
<td><p>gettxoutsetinfo</p></td>
<td></td>
<td><p>Returns statistics about the unspent transaction output (UTXO) set</p></td>
<td><p>N</p></td>
</tr>
<tr class="odd">
<td><p><a href="getwork" title="wikilink">getwork</a></p></td>
<td><p>[data]</p></td>
<td><p>If [data] is not specified, returns formatted hash data to work on:</p>
<ul>
<li>&quot;midstate&quot; : precomputed hash state after hashing the first half of the data</li>
<li>&quot;data&quot; : block data</li>
<li>&quot;hash1&quot; : formatted hash buffer for second hash</li>
<li>&quot;target&quot; : little endian hash target</li>
</ul>
<p>If [data] is specified, tries to solve the block and returns true if it was successful.</p></td>
<td><p>N</p></td>
</tr>
<tr class="even">
<td><p>help</p></td>
<td><p>[command]</p></td>
<td><p>List commands, or get help for a command.</p></td>
<td><p>N</p></td>
</tr>
<tr class="odd">
<td><p>importprivkey</p></td>
<td><p><Gridcoinprivkey> [label] [rescan=true]</p></td>
<td><p>Adds a private key (as returned by dumpprivkey) to your wallet. This may take a while, as a <a href="How_to_import_private_keys#Import_Private_key.28s.29" title="wikilink">rescan</a> is done, looking for existing transactions. <strong>Optional [rescan] parameter added in 0.8.0.</strong> Note: There's no need to import public key, as in <a href="Elliptic_Curve_Digital_Signature_Algorithm" title="wikilink">ECDSA</a> (unlike RSA) this can be computed from private key.</p></td>
<td><p>Y</p></td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>listaddressgroupings</p></td>
<td></td>
<td><p>Returns all addresses in the wallet and info used for coincontrol.</p></td>
<td><p>N</p></td>
</tr>
<tr class="even">
<td><p>listreceivedbyaccount</p></td>
<td><p>[minconf=1] [includeempty=false]</p></td>
<td><p>Returns an array of objects containing:</p>
<ul>
<li>&quot;account&quot; : the account of the receiving addresses</li>
<li>&quot;amount&quot; : total amount received by addresses with this account</li>
<li>&quot;confirmations&quot; : number of confirmations of the most recent transaction included</li>
</ul></td>
<td><p>N</p></td>
</tr>
<tr class="odd">
<td><p>listreceivedbyaddress</p></td>
<td><p>[minconf=1] [includeempty=false]</p></td>
<td><p>Returns an array of objects containing:</p>
<ul>
<li>&quot;address&quot; : receiving address</li>
<li>&quot;account&quot; : the account of the receiving address</li>
<li>&quot;amount&quot; : total amount received by the address</li>
<li>&quot;confirmations&quot; : number of confirmations of the most recent transaction included</li>
</ul>
<p>To get a list of accounts on the system, execute:</p>
<p><em>$ gridcoinresearchd listreceivedbyaddress 0 true</em></p></td>
<td><p>N</p></td>
</tr>
<tr class="even">
<td><p>listsinceblock</p></td>
<td><p>[blockhash] [target-confirmations]</p></td>
<td><p>Get all transactions in blocks since block [blockhash], or all transactions if omitted. [target-confirmations] intentionally <strong>does not</strong> affect the list of returned transactions, but only affects the returned &quot;lastblock&quot; value.<a href="https://github.com/Gridcoin/Gridcoin/pull/199#issuecomment-1514952">1</a></p></td>
<td><p>N</p></td>
</tr>
<tr class="odd">
<td><p>listtransactions</p></td>
<td><p>[account] [count=10] [from=0]</p></td>
<td><p>Returns up to [count] most recent transactions skipping the first [from] transactions for account [account]. If [account] not provided it'll return recent transactions from all accounts.</p>
<p>Example, to show 100 transactions for the default account, skipping the last 20:</p>
<p><em>$ gridcoinresearchd listtransactions &quot;&quot; 100 20</em></p></td>
<td><p>N</p></td>
</tr>
<tr class="even">
<td><p>listunspent</p></td>
<td><p>[minconf=1] [maxconf=999999]</p></td>
<td><p>Returns array of unspent transaction inputs in the wallet.</p></td>
<td><p>N</p></td>
</tr>
<tr class="odd">
<td><p>listlockunspent</p></td>
<td></td>
<td><p>Returns list of temporarily unspendable outputs</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>lockunspent</p></td>
<td><p>&lt;unlock?&gt; [array-of-objects]</p></td>
<td><p>Updates list of temporarily unspendable outputs</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>sendrawtransaction</p></td>
<td><p><hexstring></p></td>
<td><p>Submits <a href="Raw_Transactions" title="wikilink">raw transaction</a> (serialized, hex-encoded) to local node and network.</p></td>
<td><p>N</p></td>
</tr>
<tr class="even">
<td><p>sendtoaddress</p></td>
<td><p><Gridcoinaddress> <amount> [comment] [comment-to]</p></td>
<td><p><amount> is a real and is rounded to 8 decimal places. Returns the transaction ID <txid> if successful. Comment fields are for sending wallet only and are not sent with the transaction.</p></td>
<td><p>Y</p></td>
</tr>
<tr class="odd">
<td><p>setaccount</p></td>
<td><p><Gridcoinaddress> <account></p></td>
<td><p>Sets the account associated with the given address. Assigning address that is already assigned to the same account will create a new address associated with that account.</p></td>
<td><p>N</p></td>
</tr>
<tr class="even">
<td><p>setgenerate</p></td>
<td><p><generate> [genproclimit]</p></td>
<td><p><generate> is true or false to turn generation on or off.<br />
Generation is limited to [genproclimit] processors, -1 is unlimited.</p></td>
<td><p>N</p></td>
</tr>
<tr class="odd">
<td><p>settxfee</p></td>
<td><p><amount></p></td>
<td><p><amount> is a real and is rounded to the nearest 0.00000001</p></td>
<td><p>N</p></td>
</tr>
<tr class="even">
<td><p>signmessage</p></td>
<td><p><Gridcoinaddress> <message></p></td>
<td><p>Sign a message with the private key of an address.</p></td>
<td><p>Y</p></td>
</tr>
<tr class="odd">
<td><p>signrawtransaction</p></td>
<td><p><hexstring> [{&quot;txid&quot;:txid,&quot;vout&quot;:n,&quot;scriptPubKey&quot;:hex},...] [<privatekey1>,...]</p></td>
<td><p>Adds signatures to a <a href="Raw_Transactions" title="wikilink">raw transaction</a> and returns the resulting raw transaction.</p></td>
<td><p>Y/N</p></td>
</tr>
<tr class="even">
<td><p>stop</p></td>
<td></td>
<td><p>Stop Gridcoin server.</p></td>
<td><p>N</p></td>
</tr>
<tr class="odd">
<td><p>validateaddress</p></td>
<td><p><Gridcoinaddress></p></td>
<td><p>Return information about <Gridcoinaddress>.</p></td>
<td><p>N</p></td>
</tr>
<tr class="even">
<td><p>verifymessage</p></td>
<td><p><Gridcoinaddress> <signature> <message></p></td>
<td><p>Verify a signed message.</p></td>
<td><p>N</p></td>
</tr>
<tr class="odd">
<td><p>walletlock</p></td>
<td></td>
<td><p>Removes the wallet encryption key from memory, locking the wallet. After calling this method, you will need to call walletpassphrase again before being able to call any methods which require the wallet to be unlocked.</p></td>
<td><p>N</p></td>
</tr>
<tr class="even">
<td><p>walletpassphrase</p></td>
<td><p><passphrase> <timeout></p></td>
<td><p>Stores the wallet decryption key in memory for <timeout> seconds.</p></td>
<td><p>N</p></td>
</tr>
<tr class="odd">
<td><p>walletpassphrasechange</p></td>
<td><p><oldpassphrase> <newpassphrase></p></td>
<td><p>Changes the wallet passphrase from <oldpassphrase> to <newpassphrase>.</p></td>
<td><p>N</p></td>
</tr>
</tbody>
</table>

## Generic List of Commands

  - execute commands
      - Usage: execute <string::itemname> <string::parameter>
      - Found in code:
        <https://github.com/gridcoin/Gridcoin-Research/blob/733c1078253e4e17d43c256cb15e730ea73c9b9a/src/rpcblockchain.cpp#L1411>
      - list of Commands
          - restorepoint
          - reboot
          - neuralrequest
          - advertisebeacon
          - syncdpor2
          - gatherneuralhashes
          - beaconstatus
          - beaconreport
          - neuralreport
          - myneuralhash
          - superblockage
          - unusual - not finished
          - neuralhash
          - vote
            <title>
            <answer>
          - addpoll
            <title>
            <days> <question> \<answer1;answer2;answer\#\> <ShareType>
              - Sharetype -
                1=Magnitude,2=Balance,3=Both,4=CPIDCount,5=ParticipantCount
              - note that you must use underscores in place of spaces
          - votedetails
            <title>
          - listpolls
          - listpolldetails
          - listpollresults
            <title>
          - staketime
          - testnewcontract
          - rac <cpid>
          - encrypt <passphrase>
          - testboinckey
          - genboinckey
          - encryptphrase <phrase> - not working that I can tell
          - decryptphrase <phrase> - not working that I can tell
          - contract - not finished
          - wcgtest - a testing command
          - syncrac
          - dportally
          - superblockaverage
          - getlistof <keytype>
              - beacon
              - neuralsecurity
              - poll
              - project
              - vote
              - superblock
          - listdata <key>
          - chainrsa <cpid>- not working that I can tell
          - testcpidv2
          - testcpidv2
          - DISABLE\_WINDOWS\_ERROR\_REPORTING
          - testcpid
          - reindex
          - downloadblocks
          - executecode
          - volatilecode
          - startwireframe
          - tally
          - testhash
          - resetcpids
          - backupwallet
          - restorewallet
          - resendwallettx
          - postcpid
          - encrypt\_deprecated
          - findrac
  - list commands
      - Usage: list <string::itemname>
      - Found in code:
        <https://github.com/gridcoin/Gridcoin-Research/blob/733c1078253e4e17d43c256cb15e730ea73c9b9a/src/rpcblockchain.cpp#L3143>
      - list of Commands
          - networktime
          - rsaweight
          - explainmagnitude
          - magnitude
          - debug3
          - currenttime
          - magnitudecsv
          - opencontracts
          - detailmagnitudecsv
          - mymagnitude
          - rsa
          - projects
          - leder <magnitude>
          - network
          - validcpids
          - cpids

<!-- end list -->

1.  From block timestamp, unless transaction was already in memory pool
    then the local time when the client added the transaction to its
    memory pool
