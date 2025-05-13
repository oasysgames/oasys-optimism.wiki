We offer a shell script designed to ensure your Verse is operating smoothly. Should any issues arise, notifications will be sent via Slack or Discord.

By executing this script at regular intervals, for instance through cron, you'll be promptly alerted if anything goes awry. We encourage you to incorporate this shell script into your infrastructure monitoring system. Despite Verse being a blockchain, traditional web2 monitoring approaches, such as health checks and tracking CPU and memory usage, remain effective. This script specifically checks for L2-related concerns.

To set up notifications for Slack/Discord endpoints, please follow the links below:
- [Slack | Sending messages using incoming webhooks](https://api.slack.com/messaging/webhooks)
- [Discord | Intro to Webhooks](https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks)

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

# Send message settings
export DISCORD_WEBHOOK_URL=https://discord.com/api/webhooks/xxx/xxx
export SLACK_WEBHOOK_URL=https://hooks.slack.com/services/xxx/xxx/xxx
```

Download scripts, then execute script:
[oasys-opstack-monitoring.sh](https://gist.github.com/georgefuru/d82f39a9fb7818cfcc99f50e0f861e09)

```bash
bash oasys-opstack-monitoring.sh --output ~/oasys-opstack-monitoring.log
```
An output path for the log file can be specified using the optional "--output" option. If omitted, the log will be output to "~/oasys-opstack-monitoring.log".

Please schedule the above shell script to run regularly using cron or similar tools.  
We recommend setting it up to run with ample intervals due to the lengthy time it takes to execute a script once.

After setup, please check the log file (the default path is '~/oasys-opstack-monitoring.log') to confirm that the script is working correctly.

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

# Send message settings
export DISCORD_WEBHOOK_URL=https://discord.com/api/webhooks/xxx/xxx
export SLACK_WEBHOOK_URL=https://hooks.slack.com/services/xxx/xxx/xxx
```

Download scripts, then execute script:
[oasys-optimism-monitoring.sh](https://gist.github.com/georgefuru/eaf9c1618f6662a5a648fb9a77fbe126)

```bash
bash oasys-optimism-monitoring.sh --output ~/oasys-optimism-monitoring.log
```
An output path for the log file can be specified using the optional "--output" option. If omitted, the log will be output to "~/oasys-optimism-monitoring.log".

Please schedule the above shell script to run regularly using cron or similar tools.

After setup, please check the log file (the default path is '~/oasys-optimism-monitoring.log') to confirm that the script is working correctly.