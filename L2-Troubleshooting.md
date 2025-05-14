We provide a shell script for troubleshooting L2. By utilizing this script, you can verify whether your L2 is functioning properly or if there are any troubles. If there are no problems, the final output will be `All checks passed. System is operational`. If any unexpected errors or issues arise, it indicates that there may be some problems.

# For Verse v1
## Getting Started
Export the environment variables as below:
```sh
# Endpoints
export L1_HTTP_URL=https://rpc.mainnet.oasys.games
export L2_HTTP_URL=https://...

# Chain ID
export L2_CHAIN_ID=XXX...

# L2 middleware accounts
# Obtain those address from the site bellow:
# https://tools-fe.oasys.games/check-verse
export PROPOSER_ADDRESS=0x00... (L2OutputOracleProposer)
export BATCHER_ADDRESS=0x00... (BatchSender)
export MESSAGE_PROVER_ADDRESS=0x00...(set in message-relayer)
export MESSAGE_RELAYER_ADDRESS=0x00... (MessageRelayer)
export VERIFY_SUBMITTER_ADDRESS=0x00.. (set in verse-verifier)
# Contract addresses
export OUTPUT_ORACLE_ADDRESS=0x00... (L2OutputOracleProxy)
export L2_BLOCK_TIME=X (l2BlockTime in deploy-config.json)
export OUTPUT_ORACLE_SUBMISSION_INTERVAL=X (l2OutputOracleSubmissionInterval in deploy-config.json)

# API Endpoints
export MESSAGE_RELAYER_API_URL=http://... (Message Relayer API | ex. http://127.0.0.1:7300)
```

Download scripts, then execute script:
[oasys-opstack-troubleshoot.sh](https://gist.github.com/tak1827/53089adfa6797a189f6e1ec025768d7a)
```bash
bash oasys-opstack-troubleshoot.sh
```

Please ensure the final output reads `All checks passed. System is operational`. If not, there may be an issue with your building setup. Follow the instructions provided in the output carefully.

# For Verse v0
## Getting Started
Export the environment variables as below:
```sh
# Endpoints
export L1_HTTP_URL=https://rpc.mainnet.oasys.games
export L2_HTTP_URL=https://...

# Chain ID
export L2_CHAIN_ID=XXX...

# L2 middleware accounts
# refer to the Oasys documentation for address list:
# https://docs.oasys.games/docs/verse-developer/how-to-build-verse/optional-configs#address-list
export SEQUENCER_ADDRESS=0x00... (OVM_Sequencer)
export PROPOSER_ADDRESS=0x00... (OVM_Proposer)
export MESSAGE_RELAYER_ADDRESS=0x00... (set in message-relayer)
export VERIFY_SUBMITTER_ADDRESS=0x00.. (set in verse-submitter)
# Contract addresses
export CANONICAL_TRANSACTION_CHAIN_ADDRESS=0x00... (CanonicalTransactionChain)
export STATE_COMMITMENT_CHAIN_ADDRESS=0x00... (StateCommitmentChain)

# API Endpoints
export MESSAGE_RELAYER_API_URL=http://... (Message Relayer API | ex. http://127.0.0.1:7300)
```

Download scripts, then execute script:
[oasys-optimism-troubleshoot.sh](https://gist.github.com/tak1827/dd33a42cfc1dca0141562897e1832579)
```bash
bash oasys-optimism-troubleshoot.sh
```

Please ensure the final output reads `All checks passed. System is operational`. If not, there may be an issue with your building setup. Follow the instructions provided in the output carefully.
