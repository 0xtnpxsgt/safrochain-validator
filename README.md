# Safrochain Testnet Node Setup (Beginner-Friendly Guide)

This guide explains how to install and run a Safrochain testnet node on a VPS.
It is intentionally simple — copy, paste, follow along.

Works on:
Ubuntu 20.04+
Any normal VPS (2GB RAM+, 20GB disk minimum)



# Requirements
Requirement	Minimum
OS	Ubuntu 20.04+
RAM	2GB (4GB recommended)
Disk	20GB free (50GB recommended)
Access	sudo privileges
Ports	26656, 26657, 1317, 9090

## 📁 Testnet Details

Chain ID: safro-testnet-1
Genesis File: https://genesis.safrochain.com/testnet/genesis.json
Main Seed Node:
2242a526e7841e7e8a551aabc4614e6cd612e7fb@88.99.211.113:26656
Token Unit: usaf
Node Home Directory: $HOME/.safrochain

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
