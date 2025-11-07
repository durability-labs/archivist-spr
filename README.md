# Deprecated

This repository and appropriate endpoints are deprecated in favor of [archivist-config](https://github.com/durability-labs/archivist-config).


# Archivist SPR records

 Repository contains [Archivist bootstrap nodes](https://docs.archivist.storage/learn/run#archivist-bootstrap-node) SPR records.


## Get records

```shell
# Networks list
curl https://spr.archivist.storage

# Archivist
curl https://spr.archivist.storage/testnet
curl https://spr.archivist.storage/testnet/archivist

# All Archivist records
for network in $(curl -s https://spr.archivist.storage); do
  echo "Network: ${network}"
  curl -s "https://spr.archivist.storage/${network}"
  echo -e "\n----\n"
done
```


## Update records

 Update files with SPR/ENR records or add new ones for the new network in the `<network>-<nodes>.txt` format
  - `devnet-geth.txt`
  - `devnet-archivist.txt`
  - `testnet-archivist.txt`
  - `mainnet-archivist.txt`
