# Running DevNet


DevNet is a client of the protocol, that only runs WebAssembly and State transition function. E.g. doesn't interact with network at all. This allows to easily develop using this as your mock backend.

## Compile DevNet

    git clone 
    cd test-utils/ganache
    cargo build

## Run DevNet

    cargo run

To interact with it, you can use JSON RPC.
To submit transaction:
    
     curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","id":1,"method":"receive_transaction","params": [{"nonce":0,"sender":1,"receiver":2,"amount":10}]}' 127.0.0.1:3030

To call a readonly view:

    curl -X POST -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","id":1,"method":"view","params":[{"account":1}]}' 127.0.0.1:3030