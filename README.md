# Safrochain Testnet Node Setup (Beginner-Friendly Guide)

This guide explains how to install and run a Safrochain testnet node on a VPS.
It is intentionally simple — copy, paste, follow along.

Works on:
Ubuntu 20.04+
Any normal VPS (2GB RAM+, 20GB disk minimum)

![Safrochain](https://img.shields.io/badge/Safrochain-Testnet-purple?style=for-the-badge&logo=cosmos)
![Node](https://img.shields.io/badge/Node-Online-success?style=for-the-badge)
![Go](https://img.shields.io/badge/Golang-1.23-blue?style=for-the-badge&logo=go)
![Server](https://img.shields.io/badge/Server-Ubuntu_20.04-orange?style=for-the-badge&logo=ubuntu)


# Requirements
- Requirement	Minimum
- OS	Ubuntu 20.04+
- RAM	2GB (4GB recommended)
- Disk	20GB free (50GB recommended)
- Access	sudo privileges
- Ports	26656, 26657, 1317, 9090

## 📁 Testnet Details

- Chain ID: safro-testnet-1
- Genesis File: https://genesis.safrochain.com/testnet/genesis.json
- Main Seed Node: 2242a526e7841e7e8a551aabc4614e6cd612e7fb@88.99.211.113:26656
- Token Unit: usaf
- Node Home Directory: $HOME/.safrochain

## 🚀 Step-by-Step Setup
## 2. Install Dependencies
```
sudo apt update
sudo apt install -y git make jq build-essential wget curl
```

## 3. Install Go 1.23.9
```
wget https://go.dev/dl/go1.23.9.linux-amd64.tar.gz
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf go1.23.9.linux-amd64.tar.gz
rm go1.23.9.linux-amd64.tar.gz
```

## Add Go paths:
```
export PATH=$PATH:/usr/local/go/bin
export GOPATH=$HOME/go
export PATH=$PATH:$GOPATH/bin
mkdir -p $GOPATH

echo 'export PATH=$PATH:/usr/local/go/bin:$HOME/go/bin' >> $HOME/.bashrc
echo 'export GOPATH=$HOME/go' >> $HOME/.bashrc
source $HOME/.bashrc
```

## Verify:
```
go version
```

## 4. Download Safrochain Node & Build
```
git clone https://github.com/Safrochain-Org/safrochain-node.git
cd safrochain-node
git checkout release/v0.1.0
make install
cd ..
```

## Check binary:
```
safrochaind version
```

## 5. Initialize the Node
```
export HOME_NODE=$HOME/.safrochain
echo 'export HOME_NODE=$HOME/.safrochain' >> ~/.bashrc
source ~/.bashrc

MONIKER="my-safro-node"
safrochaind init "$MONIKER" --chain-id safro-testnet-1 --home $HOME_NODE
```

## 6. Download Genesis File
```
curl -L -o $HOME_NODE/config/genesis.json https://genesis.safrochain.com/testnet/genesis.json
jq . $HOME_NODE/config/genesis.json
```

## 7. Configure app.toml
```
cat > "$HOME_NODE/config/app.toml" <<EOL
minimum-gas-prices = "0.001usaf"

[api]
enable = true
swagger = true
address = "tcp://0.0.0.0:1317"

[grpc]
enable = true
address = "0.0.0.0:9090"

[grpc-web]
enable = true

[mempool]
max-txs = 5000

[telemetry]
enabled = false

[streaming.abci]
keys = []
plugin = ""
stop-node-on-err = true
EOL
```
## 8. Configure config.toml

## Find VPS external IP:
```
curl ifconfig.me
```

## Use it:
```
EXTERNAL_IP="YOUR_VPS_IP"
MONIKER="my-safro-node"

cat > "$HOME_NODE/config/config.toml" <<EOL
proxy_app = "tcp://127.0.0.1:26658"
moniker = "$MONIKER"

[rpc]
laddr = "tcp://0.0.0.0:26657"

[p2p]
laddr = "tcp://0.0.0.0:26656"
external_address = "$EXTERNAL_IP:26656"
seeds = "2242a526e7841e7e8a551aabc4614e6cd612e7fb@88.99.211.113:26656"
pex = true

[tx_index]
indexer = "kv"
EOL
```

## Optional extra peers + disable PEX:
```
sed -i -e "s|^seeds *=.*|seeds = \"2242a526e7841e7e8a551aabc4614e6cd612e7fb@88.99.211.113:26656,642dfd491b8bfc0b842c71c01a12ee1122f3dafe@46.62.140.103:26656\"|" \
-e "s|^persistent_peers *=.*|persistent_peers = \"2242a526e7841e7e8a551aabc4614e6cd612e7fb@88.99.211.113:26656,642dfd491b8bfc0b842c71c01a12ee1122f3dafe@46.62.140.103:26656\"|" \
-e "s|^pex *=.*|pex = false|" $HOME_NODE/config/config.toml

9. Configure client.toml
cat > "$HOME_NODE/config/client.toml" <<EOL
chain-id = "safro-testnet-1"
keyring-backend = "os"
output = "json"
node = "tcp://localhost:26657"
EOL
```

## 10. Open Required Ports
```
sudo ufw allow 26656/tcp
sudo ufw allow 26657/tcp
sudo ufw allow 1317/tcp
sudo ufw allow 9090/tcp

sudo ufw deny 26658/tcp
sudo ufw deny 6060/tcp

sudo ufw enable
sudo ufw status
```

## 11. Start the Node

## Reset state (recommended):
```
safrochaind tendermint unsafe-reset-all --home $HOME_NODE
```

## Start:
```
safrochaind start --home $HOME_NODE > $HOME_NODE/safrochaind.log 2>&1 &
```

## Check logs:
```
tail -f $HOME_NODE/safrochaind.log
```

## 12. Check Sync Status
```
curl http://localhost:26657/status | jq .result.sync_info
```

## Wait until:
"catching_up": false

## 13. Stop the Node
```
pkill safrochaind
```

## 🧭 Useful Commands
## Check node status
```
curl http://localhost:26657/status
```
## View logs
```
tail -f $HOME_NODE/safrochaind.log
```

## Validator list
```
safrochaind query staking validators --limit 1000
```

# 🏛️ Join as Validator
### ⚡ Quickstart Validator Guide

This section covers wallet creation, securing keys, registering a validator, updating metadata, unjailing, recovery, redelegation, and reward management.

## 1️⃣ Create a Wallet (File Keyring)
```
echo "Enter a name for your validator wallet (e.g., validator):"
read WALLET_NAME
export WALLET_NAME=$WALLET_NAME

safrochaind keys add "$WALLET_NAME" --keyring-backend file
```

## ⚠️ Save the mnemonic offline — it is the ONLY recovery method.

## Verify:
```
safrochaind keys list --keyring-backend file
```

## Get address:
```
safrochaind keys show "$WALLET_NAME" -a --keyring-backend file
```

## 2️⃣ Secure the Wallet (Encrypt Key)
Export the key:
```
safrochaind keys export "$WALLET_NAME" --keyring-backend file > "$WALLET_NAME"_key.json
```

Encrypt:
```
gpg -c "$WALLET_NAME"_key.json
```

💾 Store the encrypted .gpg file in offline or secure storage.

## 3️⃣ Request Faucet Tokens
Visit:
🔗 https://faucet.safrochain.com

Check balance:
```
safrochaind query bank balances $(safrochaind keys show "$WALLET_NAME" -a --keyring-backend file)
```

## 4️⃣ Register Validator
Ensure node is fully synced:
```
curl http://localhost:26657/status | jq '.result.sync_info.catching_up'
```

Must return:
- false

## Get consensus key:
```
PUBKEY=$(safrochaind tendermint show-validator)
```

## Create validator.json
```
cat > validator.json <<EOL
{
  "pubkey": $PUBKEY,
  "amount": "20000000usaf",
  "moniker": "YourMoniker",
  "identity": "",
  "website": "",
  "security": "",
  "details": "My Safrochain testnet validator",
  "commission-rate": "0.1",
  "commission-max-rate": "0.2",
  "commission-max-change-rate": "0.01",
  "min-self-delegation": "1"
}
EOL
```

## Submit:
```
safrochaind tx staking create-validator validator.json \
  --from "$WALLET_NAME" \
  --chain-id safro-testnet-1 \
  --keyring-backend file \
  --fees 5000usaf \
  --gas auto \
  --gas-adjustment 1.3 \
  --yes
```

## 5️⃣ Update Validator Metadata
```
safrochaind tx staking edit-validator \
  --new-moniker "nodeltd" \
  --identity "your_keybase_id" \
  --website "https://yourwebsite.com" \
  --details "Professional validator on Safrochain" \
  --from "$WALLET_NAME" \
  --chain-id safro-testnet-1 \
  --keyring-backend file \
  --fees 5000usaf \
  --gas auto \
  --gas-adjustment 1.3 \
  --yes
```

## 🔑 Keybase Setup (for image + credibility)
Go to https://keybase.io
Create username
Add profile photo
Add proofs (GitHub, website, etc.)
Make profile public

Explorer avatar support uses --identity <keybase_id>.

# Other Commands

## Unjail a Validator
```
safrochaind tx slashing unjail \
  --from "$WALLET_NAME" \
  --chain-id safro-testnet-1 \
  --keyring-backend file \
  --fees 5000usaf \
  --gas auto \
  --yes
```

## Check status:
```
export VALOPER_ADDRESS=$(safrochaind keys show "$WALLET_NAME" --bech val -a --keyring-backend file)
safrochaind query staking validator $VALOPER_ADDRESS
```

## 7️⃣ Restore Wallet From Mnemonic
```
safrochaind keys add "$WALLET_NAME" --recover --keyring-backend file
```

Paste your 24-word mnemonic.

## 8️⃣ Redelegate (If Unbonding)
```
safrochaind tx staking delegate $VALOPER_ADDRESS 20000000usaf \
  --from "$WALLET_NAME" \
  --keyring-backend file \
  --chain-id safro-testnet-1 \
  --fees 5000usaf \
  --gas auto \
  --yes
```

## 9️⃣ Monitoring Tools & Rewards

Set variables:
```
export DELEGATOR_ADDRESS=$(safrochaind keys show "$WALLET_NAME" -a --keyring-backend file)
export VALOPER_ADDRESS=$(safrochaind keys show "$WALLET_NAME" --bech val -a --keyring-backend file)

Validator status:
safrochaind query staking validator $VALOPER_ADDRESS

Wallet balance:
safrochaind query bank balances $DELEGATOR_ADDRESS

Rewards:
safrochaind query distribution rewards $DELEGATOR_ADDRESS

Withdraw rewards:
safrochaind tx distribution withdraw-rewards $VALOPER_ADDRESS \
  --from "$WALLET_NAME" \
  --commission \
  --chain-id safro-testnet-1 \
  --keyring-backend file \
  --fees 5000usaf \
  --yes
  ```

🔟 Best Practices (Must Follow)
🧠 Back up your mnemonic in multiple offline locations.
🔐 Encrypt key backups using GPG.
🛡️ Never store unencrypted keys on your server.
🧪 Test recovery at least once.
📊 Use monitoring (Grafana, Prometheus, node_exporter).
📁 Organize key files in restricted-permission folders.
