# Project

At the start of my previous coop a coworker got me interested in trading Bitcoin and other "alt coins" on various exchanges like [Poloniex](https://poloniex.com/) and [GDAX](https://www.gdax.com/). 

Due to the nature of these assets and how they are traded, you will often have coins spread over different wallets and exchanges. It can be challenging when you want to get a clear picture of the state of your crypto-asset portfolio and its progress over time. Each exchange can give you a snapshot of your history on that exchange, but most people have accounts on multiple exchanges, and have assets in different wallets.

I aim to make an application that is cross platform, and mobile friendly for tracking crypto-asset portfolios with integrated social features, and news updates. I will do this using the [coinmarketcap](https://www.coinmarketcap.com) API. (possibly additional APIs as I add features, and I may even use the exchange APIs for something.)

----

## Domain Objects

#### 1. Asset

This is the most basic object. Which asset and how much of it, possibly on which exchange if in an exchange.

* Relations:
    * An asset can be in a portfolio
    * An asset can be the asset of a margin position

#### 2. Portfolio

Because traders usually have accounts on different exchanges and hold coins in off-exchange wallets, being able to have multiple portfolios is key to this application. A user can define their own portfolios, name them, and then add the assets contained in that portfolio.

* Relations:
    * A portfolio contains many assets
    * An asset within a portfolio can be out on a margin position

#### 3. Watch List. 

Users can create watch lists, for assets they do not own, but want to keep an eye out for. They could be notified about important news related to the asset when logging in.

* Relations:
    * Watch list contains assets

#### 4. Margin Positions.

The exchanges let you create margin accounts where you can trade on leverage. This means that your holdings are not in the asset you have a position in, but generally in Bitcoin. So if for example your account has 3 BTC and you open LONG position on ETH. You could end up with a lot more BTC or a lot less BTC, but you that position will not directly yield you any ETH. This object would let you declare base price, liquidation price, total size of position, leverage ratio, etc...
* Margin position base is of a particular asset
* Margin positions can be in portfolios

## Human Users

#### 1. Anonymous User

Goals:
* Wants to see prices of assets
* Wants to see current state of a small portfolio
* Wants to see updated news about crypto assets.

User Relationships:
* Not registered / Has None

Domain Object Relationships:
* Has portfolio
* Has assets in portfolios

#### 2. Registered User

Goals:
* Wants to see prices of assets
* Wants to track the state of their portfolio over time (doesn't want to enter in info every time)
* Wants to see updated news about crypto assets in their portfolios.
* Wants to communicate with others and see what they are saying about crypto assets

User Relationships:
* Can follow other users posts

Domain Object Relationships:
* Has portfolio
* Has assets in portfolios
* Has margin positions

#### 3. Admin

Goals:
* View user info
* Manage user accounts if there are bugs or other support
* Manage posts

User Relationships:
* Can see all user info

Domain Object Relationships:
* An admin can also act as a registered user and have all the same domain object relationships
