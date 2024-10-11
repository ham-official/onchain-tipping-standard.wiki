The goal of this document is to give you a high level understanding of the current Ham system for checking for and sending onchain tips. 

# Smart contracts

### Tipping Token Registry

This introduces the concept of "tipping coins", coins that represent a base coin and are convertible 1 to 1 at any time. Tipping coins have standard methods that allow for conversion and for "controllers" to send these tokens on a users behalf when tipped. When a tipping coin is registered a new ERC20 token is created that acts as the tipping token and its associated with a given tipping symbol which can be any string of characters (ie $DEGEN or $HAM).

![](https://i.imgur.com/DHko9mj.png)

### Tipping Token

Tipping tokens are created via the tipping token registry. Benefits of creating a 1 to 1 convertible tippable version of a coin is that it allows for standardized tipping functionality for all existing and future ERC20 coins. It also improves security in that controllers (addresses approved to send tips on a user's behalf) do not have access to all a users coins, only those coins that they've specifically converted to be tipped. 

![](https://i.imgur.com/OWsDHL9.png)

### Checking casts
There are several processes that check casts for valid tipping syntax. Only casts for users with balance of tipping coins are checked. Tipping coin balances are indexed via a separate process. Checking casts can be done on a per app basis. A separate streaming service checks casts as they come in, checks balances, and submits to the queue if valid. This is a ham specific service. We can allow other applications to submit valid tips to the queue (ie a Degen service). 

![](https://i.imgur.com/vp9PpqI.png)

### Tipping service
There are 6 different approved wallet addresses that are able to send tips on Ham chain automatically. Each running service processes its own batch of transactions. I'm thinking that approved apps can submit valid tips to the queue and this service can process them. If on Ham chain we can use the FID/wallet mapping stored on chain to automatically get their default address, otherwise the service can explicitly pass in the from/to address rather than FID.

![](https://i.imgur.com/YSCWZIj.png)

### Approved apps

This would be net new functionality. Approved apps could act in place of the check casts service to submit their own valid tips which will be processes by the Tipping Service. Approved apps could call an endpoint to add a tip to the queue, or an endpoint to invalidate an unsent tip. We can add a new field, something like `deferUntil`, which would defer the tipping system from sending the tip until after the specified time period. 

![](https://i.imgur.com/C23m3xb.png)






