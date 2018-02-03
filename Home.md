Welcome to the Origin Demo-Dapp wiki!

Contract Addresses
===
This is the address of our `Listing` contract on the test networks. 

On Ropsten (3)

      "address": "0x846583c59c809c3b16f6669c18b594fc7cc10c19"

On Rinkeby (4)

      "address": "0x8866743c7cc7073876b9b5018490a83383804f92"

Troubleshooting 
===
Usual steps to clear up common problems:
1. Change Metamask network to different network, and then back to the one you're working on. (This forces it to re-load account information.)
2. Disable Metamask in Chrome, and then re-enable this. (This forces it to discard anything it's cached, which causes `Error: the tx doesn't have the correct nonce.`) 
3. Clean blockchain state with `truffle networks --clean`
4. Delete Truffle compiled contracts and re-compile: `rm -rf build/contracts && truffle compile --all`

Inspecting and debugging local blockchain
===
In truffle console, the following commands are useful:

Make a new listing in truffle:
```
Listing.at(CONTRACT_ADDR_HERE).create.call(IFPS_HASH_HERE, PRICE_HERE, QTY_HERE)
```
Get a listing:
```
Listing.at(CONTRACT_ADDR_HERE).getListing.call(LISTING_INDEX_HERE)
```
Get number of listings:
```
Listing.at(CONTRACT_ADDR_HERE).listingsLength.call()
```

Note that you are going to have to change the contract address to match your local contract. When you migrate contracts, the contract address will be shown and look similar to this:
```
  Deploying Listing...
  ... 0xe865338936087891d7dbbd96ba5331ca174bb2a785bb596537a57260aa5560e1
  Listing: 0x345ca3e014aaf5dca488057592ee47305d9b3e10
```
In this case, the `Listing` contract is now at `0x345ca3e014aaf5dca488057592ee47305d9b3e10`. 

A complete call would look like this:
```
truffle(develop)> Listing.at("0x345ca3e014aaf5dca488057592ee47305d9b3e10").getListing.call(0)
[ { [String: '0'] s: 1, e: 0, c: [ 0 ] },
  '0x627306090abab3a6e1400e9345bc60c78a8bef57',
  '0x4f32f7a7d40b4d65a917926cbfd8fd521483e7472bcc4d024179735622447dc9',
  { [String: '3999000000000000000'] s: 1, e: 18, c: [ 39990 ] },
  { [String: '1'] s: 1, e: 0, c: [ 1 ] } ]
```


