## Creating Baskets on WandX

_A [short video](https://youtu.be/U09JQWTmEjI) demonstrating Baskets on WandX_

Step by step guide:

0. After opening the desktop app and [logging in](https://github.com/WandXDapp/desktop_app/wiki/Login---SignUp), make sure you have created/imported an Ethereum wallet. If not, have a look [here](https://github.com/WandXDapp/desktop_app/wiki/Create-Wallet#creating-an-ethereum-wallet-address). Now  select the Main Etheruem network, by hovering on the top of the desktop app and clicking on Network > ETH > MAINNET. 

![image](https://user-images.githubusercontent.com/22425782/74906383-e519c700-53d6-11ea-98cb-b6991b3176c7.png)

1. Now click on the logo with 3 small horizontal lines, on the upper-left side of the screen, to find the 'Basket' section at the third last position in the list. Head over to it.

![image](https://user-images.githubusercontent.com/22425782/74903801-12af4200-53d0-11ea-8945-3ffe0eca19e9.png)

2. If you haven't logged in already, you'll receive a popup, in which you can select 'ETH' as exchange and the address of your choice. Then enter the address' password and click on 'Use Wallet'.

![image](https://user-images.githubusercontent.com/22425782/75012191-82443080-54a7-11ea-9a8d-db9f83f237de.png)

3. Even after logging in to Basket section, you will still always have the option on the top, to change your 'Exchange'/'Blockchain' and corresponding 'Address' (though for baskets, we only support ETH for the timing).

![image](https://user-images.githubusercontent.com/22425782/75012068-35f8f080-54a7-11ea-8636-84673b204145.png)

4. After logging in, first head over to the 'Wallet' tab, to check out your mainnet balance. If you do not have any WXETH, deposit some by entering its amount (0.001 should be good enough for a start) and clicking on 'Deposit' button. _Do note that the value of 1 WXETH = 1 ETH_

![image](https://user-images.githubusercontent.com/22425782/75012888-14990400-54a9-11ea-9bf2-253ebed7c9f1.png)

Then click on 'Confirm' in the popup that follows

![image](https://user-images.githubusercontent.com/22425782/75012934-2d091e80-54a9-11ea-870b-e14fd3544bd0.png)

Wait, switch tabs and come back to this tab again, to see your updated WXETH balance

![image](https://user-images.githubusercontent.com/22425782/75021738-e2909d80-54ba-11ea-8c05-9cc15cb5bbc5.png)

Only depositing is not enough, you must also authorize the WXETH contract some WXETH, so that it can spend those, on your behalf. You do this by entering the appropriate amount in the field under 'Authorize Tokens' column, and click on 'Authorize' button, and then 'Confirm' on the popup that follows. _Note that the value you enter in this field will be the total amount that you authorize. If you had authorized 0.001 WXETH earlier, then if you authorize 0.002 WXETH, then the final authorized amount will be 0.002, and NOT 0.003. You can also **withdraw** this WXETH, any time later_

![image](https://user-images.githubusercontent.com/22425782/75022895-e6252400-54bc-11ea-8bda-e2aef8e3c0d6.png)

5. After authorization, go to 'Create Token Baskets' tab. Enter the name you'd like to give to your basket, select the tokens from the dropdown, you wish to have in your basket. **Even if you do not own the tokens you wish to have in your basket, you would be allowed to buy them using your ETH, before creating the basket.**

![Screenshot 1](https://user-images.githubusercontent.com/20437319/76611115-fff7db00-653f-11ea-8385-a7ea597376f9.png)

Now enter the quantities of these tokens that you want in your basket. You can check the 'Current Price (ETH)' of the tokens carefully, before entering the amounts. The price being shown, is for 1 token. Also enter the 'Selling Price in WXETH' that you want for your basket. This means, when someone else buys your basket, you'll be receiving this amount in WXETH. You can refer to 'Total Basket Value', to get the base value of your basket, found by summing token price * quantity for all the tokens, to decide the selling price for your basket. Then click on 'Create Basket with Trade', indicating that you'll first trade/buy the tokens you don't own, and then create a basket.

![Screenshot 2](https://user-images.githubusercontent.com/20437319/76611301-4ea57500-6540-11ea-8fd1-35abf41562f0.png)

On the next popup, click on 'YES' if you wish to create the basket, immediately after the trade. And click on 'NO', if you only wish to trade now, and create a basket some time later. Either way, you'll be trading/buying the tokens first.

![Screenshot 3](https://user-images.githubusercontent.com/20437319/76611442-83b1c780-6540-11ea-8973-85b23b5fc083.png)

6. I clicked on 'YES'. On the following popup, you'll see the default quantities of tokens, same as the ones you entered before. You can _increase_ their amounts for trade, but _not_ decrease them, as then you won't be able to create your basket.

![Screenshot  4](https://user-images.githubusercontent.com/20437319/76611546-b2c83900-6540-11ea-88f0-d229de40dbfc.png)

Then click on 'Check Trade Rates', to get all possible offers for tokens, from Kyber, Bancor and Uniswap Exchanges. In this case, 'AIX' was only available on Bancor, so we only have 1 offer for it.

![Screenshot 5](https://user-images.githubusercontent.com/20437319/76611605-cecbda80-6540-11ea-8518-5b41accf8b89.png)

Now click on 'Prepare Best Trade', to automatically select the exchange that provides your tokens, for the amounts you specified, at the **cheapest price**. (no comparison between exchanges required, as we only have a single offer in this case)<br />

![Screenshot 6](https://user-images.githubusercontent.com/20437319/76611665-e73bf500-6540-11ea-9438-72582444ab81.png)

Now click on 'Confirm Best Trade', to get your tokens bought, and basket creation process initiated. <br />

![Screenshot 7](https://user-images.githubusercontent.com/20437319/76611782-0cc8fe80-6541-11ea-8662-8cd7594d000d.png)

Please take a careful note of the following (the notifications in the background on the right side in the image above) <br />
  - _DO NOT MAKE ANY TRANSACTIONS USING YOUR ADDRESS (with which you initiated basket creation), UNTIL YOUR BASKET GETS PUBLISHED TO THE BLOCKCHAIN. OTHERWISE IT MAY NOT GET PUBLISHED AT ALL._

7. Now, in a span of about 5 min, if you close the Desktop App after clicking the 'Confirm Best Trade' or 'Create Basket' button, when you come back to the app, you will see under the 'My Token Baskets' tab's 'Pending' section, your basket has been listed, with its status as 'Pending'. <br />
For technical reasons, your basket creation process had to be paused. _Do note the notification in the image below._ You can easily resume the creation process by clicking on the 'Resume' button.

![Screenshot 10](https://user-images.githubusercontent.com/20437319/76612979-50246c80-6543-11ea-9b7f-ce7190b17eac.png)

You may click anywhere on the row as shown below, to view the basket details.

![Screenshot 8](https://user-images.githubusercontent.com/20437319/76613065-6c280e00-6543-11ea-9794-1e670d8bea10.png)

![Screenshot 9](https://user-images.githubusercontent.com/20437319/76613108-7fd37480-6543-11ea-8a24-254f9834f46f.png)

_**NOTE**: PLEASE WAIT AND DO NOT CLOSE THE DESKTOP APPLICATION UNTIL THE LOADER STOPS ON APPLICATION. 

![Screenshot 11](https://user-images.githubusercontent.com/20437319/76616554-43574700-654a-11ea-8da0-e20d557586ed.png)

Now again if you close the d-app (desktop-app) anytime from now on, whenever you come back, you'll either see it under 'Pending' section as 'Processing' 

![Screenshot 12](https://user-images.githubusercontent.com/20437319/76616675-8fa28700-654a-11ea-9e75-83ae8223f630.png)

OR, under 'Active' section with the option to 'Liquidate'. This confirms that your basket is now published on the Ethereum blockchain and others can view as well as buy it.

![Screenshot 14](https://user-images.githubusercontent.com/20437319/76616753-ba8cdb00-654a-11ea-89d9-38e9068f4a91.png)

8. You also have the option to go to 'Token Baskets' tab, and have a look at all the baskets you can buy

![Screenshot 15](https://user-images.githubusercontent.com/20437319/76616873-0475c100-654b-11ea-8292-6f9a599542df.png)

![Screenshot 17](https://user-images.githubusercontent.com/20437319/76617240-e65c9080-654b-11ea-9346-55020e3fd64b.png)

You may click on the basket name box or token detail box of the basket as shown above, to view the basket details

![Screenshot 16](https://user-images.githubusercontent.com/20437319/76617700-dd1ff380-654c-11ea-8526-562bc0da9dd3.png)

Scroll down a bit, to be able to 'Buy' it

![Screenshot 29](https://user-images.githubusercontent.com/20437319/76617841-23755280-654d-11ea-94ce-5e96a1f2165d.png)

As well as the basket can be buy by clicking the buy button which is shown in the image below.

![Screenshot 18](https://user-images.githubusercontent.com/20437319/76618280-36d4ed80-654e-11ea-91ff-f04946c229cd.png)

![Screenshot 19](https://user-images.githubusercontent.com/20437319/76618313-4eac7180-654e-11ea-8007-d72616598385.png)

![Screenshot 21](https://user-images.githubusercontent.com/20437319/76618378-77346b80-654e-11ea-8230-4ad6d21b01f3.png)

As the message in the image above says, go to 'My Token Baskets > Active' section to take a look at your newly bought basket

![Screenshot 24](https://user-images.githubusercontent.com/20437319/76618477-a64add00-654e-11ea-8d82-87d137d4b2ee.png)

You may click anywhere on the row as shown below, to view the basket details and you can Click on 'Liquidate' here to get those tokens inside your address.

![Screenshot 22](https://user-images.githubusercontent.com/20437319/76618726-4274e400-654f-11ea-9ed4-7a2c9497ae9a.png)

![Screenshot 23](https://user-images.githubusercontent.com/20437319/76618755-53255a00-654f-11ea-9ca0-937cd7a5fec9.png)

9. Now, if you want the tokens in your basket, to be transferred to your ETH address, click on 'Liquidate' button. Then, a popup will follow. Click on 'Liquidate' here as well to get those tokens inside your address <br />
_Note: You can only liquidate baskets that you own. Hence you need to first buy the basket that you haven't created or do not own, so as to have the tokens of that basket inside your ETH address._

![Screenshot 24](https://user-images.githubusercontent.com/20437319/76619222-5ff67d80-6550-11ea-80ff-ab982b4e9d98.png)

![Screenshot 25](https://user-images.githubusercontent.com/20437319/76619274-78ff2e80-6550-11ea-87d5-cb006e740db2.png)

![Screenshot 27](https://user-images.githubusercontent.com/20437319/76619305-86b4b400-6550-11ea-8192-f9797695648a.png)


10. To verify your new tokens in your address, head over to the 'Wallet' tab, and check out your new tokens at the bottom-half <br />
The amount of my POWR increased from 0.02 to 1.02,

![Screenshot 30](https://user-images.githubusercontent.com/20437319/76619653-61747580-6551-11ea-861f-7d0689d18f53.png)

and ZRX from 0 to 0.01

![Screenshot 31](https://user-images.githubusercontent.com/20437319/76619695-7b15bd00-6551-11ea-8370-4d6bd5c8a4ff.png)

So, that's how you create, buy and liquidate a basket on WandX.

### Latest Release Update

You can now track the status of each transaction in the basket creation lifecycle, and retry failed ones.

#### Txn Status Legend
1. unsent: not yet sent to the blockchain
2. sent: sent to the blockchain and is being processed
3. confirmed: execution completed
4. processing: basket contract is created and tokens are being transferred to the basket contract.

You can retry failed transactions in 4 types of errors:
1. nonceTooLow: when you've performed another txn with the ETH address from which basket creation is initiated. Retrying does not cost extra gas fees.
2. replacementTxnUnderpriced:  when you've performed another txn with the ETH address from which basket creation is initiated, with a higher gas price than this txn. Retrying does not cost extra gas fees.
3. insuffETH: when you do not have sufficient ETH amount in your address to perform the txn. Retry after topping up your address with enough ETH.
4. EVMRevert: you've already lost the gas fees in this failed txn. When you retry, you'll have to repay the gas fees for the txn to be successful. Do note that you may lose the same amount of gas fees if it reverts again, hence be very cautious in retrying these txns. Hence it's recommended to retry only after at least 2 hours.

![WhatsApp Image 2020-05-11 at 3 02 39 PM](https://user-images.githubusercontent.com/22425782/82180730-c4daa500-98fe-11ea-9bf2-7de26f0359b2.jpeg)

























