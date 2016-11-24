# Getting started for Testnet


## for general user
### Download and install lite desktop client

## For de delegates

### Create a delegate account

1. Download and install lite desktop client
2. Create a new account from the lite client and backup securely your passphrase
3. Credit your account with at least 25Ark (ask in slack for #faucet)
4. Register your account as a delegate, choosing a unique username

### Download and Install ark-node
Install essentials:

```
sudo apt-get update
sudo apt-get install -y curl build-essential python git
```

Clone this repository
```
git clone https://github.com/arkecosystem/ark-node.git
cd ark-node
```

Install PostgreSQL (version 9.5.2)

```
sudo apt-get install -y postgresql postgresql-contrib
sudo -u postgres createuser --createdb --password $USER
createdb ark_testnet
```

Install Node.js (version 0.12.x) + npm:

```
curl -sL https://deb.nodesource.com/setup_0.12 | sudo -E bash -
sudo apt-get install -y nodejs
```

Install grunt-cli (globally):

```
sudo npm install grunt-cli -g
```

Install node modules:

```
npm install
```

### Configure ark-node

1. edit config.testnet.json
2. insert in forging.secrets the passphrase of the delegate account

### Start arknode

`npm run start:testnet`


### Ask for votes!


