## Creating Baskets on WandX

0. After opening the desktop app, make sure you have created/imported an Ethereum wallet. If not, have a look [here](https://github.com/WandXDapp/desktop_app/wiki/Create-Wallet#creating-an-ethereum-wallet-address). Now  select the Main Etheruem network, by hovering on the top of the desktop app and clicking on Network > ETH > MAINNET. 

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

_**NOTE**: PLEASE WAIT AND DO NOT SWITCH TO ANY OTHER TAB UNTIL YOU ARE REDIRECTED BACK TO 'MY TOKEN BASKETS' TAB, TO COMPLETE THE BASKET RESUME_

![image](https://user-images.githubusercontent.com/22425782/75215359-719cfe80-57b6-11ea-8962-f8bbe15c8db2.png)

Now again if you close the d-app (desktop-app) anytime from now on, whenever you come back, you'll either see it under 'Pending' section as 'Processing' 

![image](https://user-images.githubusercontent.com/22425782/75111211-48b52600-565d-11ea-9506-6c8ca051e916.png)

OR, under 'Active' section with the option to 'Liquidate'. This confirms that your basket is now published on the Ethereum blockchain and others can view as well as buy it.

![image](https://user-images.githubusercontent.com/22425782/75111769-861cb200-5663-11ea-909c-548e8c7c8628.png)

8. You also have the option to go to 'Token Baskets' tab, and have a look at all the baskets you can buy

![image](https://user-images.githubusercontent.com/22425782/75112198-8159fd00-5667-11ea-8cc0-31eea784bba7.png)

You may click on the box on the top-left corner of the basket as shown above, to view the basket details

![image](https://user-images.githubusercontent.com/22425782/75112227-c0884e00-5667-11ea-9d3e-8ee2ae3d9f26.png)

Scroll down a bit, to be able to 'Buy' it

![image](https://user-images.githubusercontent.com/22425782/75112251-eb72a200-5667-11ea-8cfb-b2c04576d3a5.png)

![image](https://user-images.githubusercontent.com/22425782/75112283-545a1a00-5668-11ea-933e-eb51d61fdb1b.png)

As the message in the image above says, go to 'My Token Baskets > Active' section to take a look at your newly bought basket

![image](https://user-images.githubusercontent.com/22425782/75112309-9aaf7900-5668-11ea-8e76-fdd445d1ebba.png)

9. Now, if you want the tokens in your basket, to be transferred to your ETH address, click on 'Liquidate' button. Then, a popup will follow. Click on 'Liquidate' here as well to get those tokens inside your address <br />
_Note: You can only liquidate baskets that you own. Hence you need to first buy the basket that you haven't created or do not own, so as to have the tokens of that basket inside your ETH address._

![image](https://user-images.githubusercontent.com/22425782/75112380-48228c80-5669-11ea-97a2-9911ab0ddd04.png)

![image](https://user-images.githubusercontent.com/22425782/75112381-4b1d7d00-5669-11ea-9011-bccaa346430c.png)

![image](https://user-images.githubusercontent.com/22425782/75113156-347b2400-5671-11ea-9e5b-8f25279c4b66.png)

10. To verify your new tokens in your address, head over to the 'Wallet' tab, and check out your new tokens at the bottom-half <br />
The amount of my AIX increased from 0 to 2,

![image](https://user-images.githubusercontent.com/22425782/75113230-f3374400-5671-11ea-8d15-ba6a14480d1c.png)

and WAND from 5 to 7

![image](https://user-images.githubusercontent.com/22425782/75113233-f6323480-5671-11ea-9450-783539a3e20d.png)

So, that's how you create, buy and liquidate a basket on WandX.
























