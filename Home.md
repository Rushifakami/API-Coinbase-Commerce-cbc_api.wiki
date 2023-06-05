# Welcome to the API-Coinbase-Commerce-cbc_api wiki!

Here you can find some usage of this library

# Library functionality:

**cbc_api.CBCApi(token='YOUR_COINBASE_COMMERCE_API')** - The main object that accepts the api key from coinbase commerce

**charge_list()** - Returns all charges

**create_charge()** - Create charge using some parameters: 

    * **name**='' - You can indicate the name of the charge that you want to create.

    * **description**='' - You can indicate the description of the charge you want to create.

    * **pricing_type**='' - The pricing_type parameter determines the specific type of charge you intend to create. Our pricing_type object consists of two distinct value options:
        * **no_price** - This pricing type lets the receiver initiate the amount they want to pay in cryptocurrency.
        * **fixed_price** - With this pricing type, you can specify the quantity of cryptocurrency you desire to receive from your customer.

    * **amount** (required only for fixed_price type!)='' - Amount of charge.

    * **currency**='' - You can indicate the currency of the charge you want to create(Example: USD, BTC, EUR, MATIC, BCH....). It can be fiat currency or cryptocurrency. The list of available cryptocurrency is available on the official website of Coinbase Commerce.
