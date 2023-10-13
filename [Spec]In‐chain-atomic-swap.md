### Motivation
Our goal is to create a contract that enables users to trade their tokens smoothly and securely.

### Definitions

- `Atomic Swap`: Think of it as a token trade that's quite straightforward – it either goes through as planned or doesn't happen at all. There are no other outcomes.
- `Order`: This is when a user proposes a trade, saying, "I'm willing to exchange a certain amount of token A for a certain amount of token B." To ensure safety, the tokens involved are kept secure within the contract until the trade is finalized.
- `Maker`: The maker is the user who initiates the trade, taking the first step in the process.
- `Taker`: The taker, on the other hand, is the user who responds to an existing trade, essentially becoming the trade's counterpart.
- `Bid`: Here, the taker has the option to make a different offer on the maker's original trade. For instance, if User A offers to trade X amount of token A for Y amount of token B, User B can make a bid, suggesting to trade X for Y minus 10. This introduces some flexibility into the trading process.

### Objectives

- `Permissionless`: The system operates without the involvement of third parties or any form of control over funds and transactions.
Guarantee of Desired Exchange: Users can trust that the contract ensures a fair exchange, preventing instances where a user receives tokens without the corresponding promised exchange.
- `Escrow Enabled`: The contract is equipped with an escrow mechanism, securely holding tokens to facilitate exchanges.
- `Refundable`: Tokens are refundable from the escrow under specific conditions, such as timeouts or order/bid cancellations.
- `Order Cancellation`: Users have the flexibility to cancel orders at any time, provided they have not yet been taken.
- `Atomicity`: The contract guarantees that each token exchange is an all-or-nothing affair, either being a complete success or an utter failure, with no middle ground.
- `Bid Management`: To create a system that enables users to actively bid on existing orders, granting makers the freedom to select bids of their preference for order completion.

### User roles

 - Maker: The maker is the user who initiates the trade, taking the first step in the process.
 - Taker: The taker,on the other hand, is the user who responds to an existing trade, essentially becoming the trade's counterpart.
 - Bidder: The taker who offer a different price for an order.

### Order creation and execution

#### Making a swap

1. A maker creates an order on the maker chain with specified parameters (see type `MakeSwap`).  The maker's sell tokens are sent to the escrow address owned by the module. The order is saved on the maker chain.
2. An `AtomicSwapPacketData` is relayed to the taker chain where in `onRecvPacket` the order is also saved on the taker chain.  
3. A packet is subsequently relayed back for acknowledgement. A packet timeout or a failure during `onAcknowledgePacket` will result in a refund of the escrowed tokens.

#### Taking a swap

1. A taker takes an order on the taker chain by triggering `TakeSwap`.  The taker's sell tokens are sent to the escrow address owned by the module.  An order cannot be taken if the current time is later than the `expirationTimestamp`.
2. An `AtomicSwapPacketData` is relayed to the maker chain where in `onRecvPacket` the escrowed tokens are sent to the taker address on the maker chain.
3. A packet is subsequently relayed back for acknowledgement. Upon acknowledgement escrowed tokens on the taker chain are sent to to the maker address on the taker chain. A packet timeout or a failure during `onAcknowledgePacket` will result in a refund of the escrowed tokens.

#### Cancelling a swap

1.  A maker cancels a previously created order.  Expired orders can also be cancelled.
2.  An `AtomicSwapPacketData` is relayed to the taker chain where in `onRecvPacket` the order is cancelled on the taker chain. If the order is in the process of being taken (a packet with `TakeSwapMsg` is being relayed from the taker chain to the maker chain), the cancellation will be rejected.
3.  A packet is relayed back where upon acknowledgement the order on the maker chain is also cancelled.  The refund only occurs if the taker chain confirmed the cancellation request.

### Order types



### Bid process

### Escrow mechanism

### Implementation details

### Handling data for query

### Future improvements

### Conclusion
