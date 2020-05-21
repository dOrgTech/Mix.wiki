Goal: Make it as easy as possible for protocols to integrate with the Mix.eth front end. Have a standard interface for interacting with protocols in both the inferface AND underlying design.

There was initially a line of thinking towards creating JSON no-code 'protocol definitions' with things like required data subscriptions and action mappings and auto-generated forms. I think there will be too many little edge cases in different protocols to make it truly useful, and that we should focus on great documentation and ease of adding protocols from a software architecture perspective - both for our own use and to help third party teams with integrations.

The app should be designed in such a way that minimal changes are needed to add a new protocol, and the changes are isolated from the rest of the system as much as possible.

### Zerion DeFi SDK
- A standardized interface for reading balances from protocols and complex assets.
- An on-chain registry of protocols and assets, with some metadata