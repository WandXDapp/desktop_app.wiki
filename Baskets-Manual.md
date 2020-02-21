## Creating baskets on WandX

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

![image](https://user-images.githubusercontent.com/22425782/75023605-1ae5ab00-54be-11ea-86ac-091c8d88aa00.png)

Now enter the quantities of these tokens that you want in your basket. You can check the 'Current Price (ETH)' of the tokens carefully, before entering the amounts. The price being shown, is for 1 token. Also enter the 'Selling Price in WXETH' that you want for your basket. This means, when someone else buys your basket, you'll be receiving this amount in WXETH. You can refer to 'Total Basket Value', to get the base value of your basket, found by summing token price * quantity for all the tokens, to decide the selling price for your basket. Then click on 'Create Basket with Trade', indicating that you'll first trade/buy the tokens you don't own, and then create a basket.

![image](https://user-images.githubusercontent.com/22425782/75024718-ebd03900-54bf-11ea-8fa1-2a439d6d6686.png)

On the next popup, click on 'YES' if you wish to create the basket, immediately after the trade. And click on 'NO', if you only wish to trade now, and create a basket some time later. Either way, you'll be trading/buying the tokens first.

![image](https://user-images.githubusercontent.com/22425782/75025399-238bb080-54c1-11ea-9e79-ae1e853272d1.png)

6. I clicked on 'YES'. On the following popup, you'll see the default quantities of tokens, same as the ones you entered before. You can _increase_ their amounts for trade, but _not_ decrease them, as then you won't be able to create your basket.

![image](https://user-images.githubusercontent.com/22425782/75025891-fb508180-54c1-11ea-852e-272953a1ec1f.png)

Then click on 'Check Trade Rates', to get all possible offers for tokens, from Kyber, Bancor and Uniswap Exchanges.

![image](https://user-images.githubusercontent.com/22425782/75026039-436fa400-54c2-11ea-9ecc-4c1e3ae58d05.png)

As you can see above, I have 2 offers for DICE, and 1 offer for HOT. Now click on 'Prepare Best Trade', to automatically select the exchange that provides your tokens, for the amounts you specified, at the **cheapest price**. <br />

Now click on 'Confirm Best Trade', to get your tokens bought, and basket creation process initiated. <br />

7. Now, in a span of about 1 min, if you close the Desktop App after clicking the 'Create Basket with Trade' or 'Create Basket' button, when you come back to the app, you will see under the 'My Token Baskets' tab's 'Pending' section, your basket has been listed, with its status as 'Pending'. For technical reasons, your basket ceation process had to be paused. You can easily resume the creation process by clicking on the 'Resume' button. Now again if you close the d-app anytime from 













