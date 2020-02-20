# Staking on WandX
* ### [Livepeer Tokens (LPT)](https://github.com/WandXDapp/desktop_app/wiki/Staking-Manual#staking-livepeer-tokens-lpt)
* ### [Tezos Tokens (XTZ)](https://github.com/WandXDapp/desktop_app/wiki/Create-Wallet/_edit#creating-a-tezos-wallet-address)


## Staking Tezos (XTZ) Tokens



## Staking Livepeer Tokens (LPT)
0. After opening the desktop app, make sure you have created/imported a Tezos wallet. If not, have a look [here](https://github.com/WandXDapp/desktop_app/wiki/Create-Wallet#creating-a-tezos-wallet-address). Now  select the Main Etheruem network, by hovering on the top of the desktop app and clicking on Network > ETH > MAINNET. 

![image](https://user-images.githubusercontent.com/22425782/74906383-e519c700-53d6-11ea-98cb-b6991b3176c7.png)

1. Now click on the logo with 3 small horizontal lines, on the upper-left side of the screen, to find the 'Staking' section at the second last. Head over to it.

![image](https://user-images.githubusercontent.com/22425782/74903801-12af4200-53d0-11ea-8945-3ffe0eca19e9.png)

2. If you haven't logged in already, you'll receive a popup, in which you can select 'ETH' as exchange and the address of your choice. Then enter the address' password and click on 'Use Wallet'.

![image](https://user-images.githubusercontent.com/22425782/74921049-2e780f80-53f3-11ea-8547-973553441470.png)

3. Even after logging in to Staking section, you will still always have the option on the top, to change your 'Blockchain' and corresponding 'Address'. Now, click on the 'Livepeer' tab.

![image](https://user-images.githubusercontent.com/22425782/74921760-3ab09c80-53f4-11ea-9260-157d828b5f9f.png)

4. You can see the amount of LPT you own at the top. If you are in need, you can click on 'Trade Now' button, to buy some, using your 'ETH' on Uniswap exchange (which tends to have very good offers in most cases).

![image](https://user-images.githubusercontent.com/22425782/74922116-c6c2c400-53f4-11ea-84ce-81b9f2b22ebb.png)

5. In case the value of 'Current Round' label is something 0 or "", click on 'Initialize' button in the 'Round Details' section, to start the 'rounds' for the Livepeer protocol.

6. After you have some LPT, the first step is to set some allowance, i.e. allowing the livepeer protocol to spend some LPTs on your behalf. You do this by clicking on 'Set' button in 'Bonding Details' section, after entering an amount you wish to allow (which can be greater than your current LPT balance). Making sure you have enough ETH to pay for the gas, click on 'Confirm' that pops up after clicking on 'Set'.

![image](https://user-images.githubusercontent.com/22425782/74923682-3afe6700-53f7-11ea-99c3-27503ca49ca2.png)

Once the transaction is confirmed, the 'Remaining Allowance' label's value must change to the allowance amount you set.

![image](https://user-images.githubusercontent.com/22425782/74923826-7a2cb800-53f7-11ea-8349-a9074c64fe9f.png)

7. After scrolling down a bit, you can see the list of 'Orchestrators' or 'Delegates', to which you stake your LPT, and who work to keep the Livepeer Network healthy. Now you have to choose an orchestrator to stake to, based on 4 key factors:
    - Fee Share: Percentage of the earned fees in ETH, that the orchestrator will distribute among its delegators, depending upon the amount they delegate/stake, relative to other delegators. You become a delegator after you delegate/stake towards an orchestrator. The higher the fee share, the better for you.
    - Reward Share: Percentage of the newly minted LPT from the round's inflation distribution, that the orchestrator will distribute among its delegators, depending upon the amount they delegate/stake, relative to other delegators. You become a delegator after you delegate/stake towards an orchestrator. The higher the reward share, the better for you
    - Stake of the orchestrator with respect to other orchestrators in the protocol. The higher, the better.
    - Your stake amount to the orchestrator, with respect to all the other users (delegators), who stake to this orchestrator. Again, the higher, the better for you.
After considering these factors, you can choose an orchestrator you'd like to stake to, by clicking on the round button on the right-most 'Bond Token' column, pertaining to your orchestrator.

![image](https://user-images.githubusercontent.com/22425782/74925125-ad704680-53f9-11ea-9927-817a91db6b35.png)

8. Now, under 'What amount would you like to bond?', you can enter the amount of LPT, you wish to stake towards your orchestrator, and click on 'Bond' button. Then click on 'Confirm' on the popup.

![image](https://user-images.githubusercontent.com/22425782/74925677-9e3dc880-53fa-11ea-95bb-d310eab0746e.png)

Do take careful note of the notifications that follow.

![image](https://user-images.githubusercontent.com/22425782/74925496-5028c500-53fa-11ea-9168-9ab5857f29d3.png)

9. Once in every 24 hours, new LPTs are minted by the protocol and all the orchestrators, after keeping their share, distribute it among their delegators. Hence, you as a delegator, you receive some LPT, once in every 24 hours. You'll be able to see these LPT under the 'Claim Earnings' section (_do note that this account is different from the account in the previous screenshot_).

![image](https://user-images.githubusercontent.com/22425782/74927044-ee1d8f00-53fc-11ea-9c78-0552457378d4.png)

Now, in order to get these LPTs inside your address, you need to first claim these, by clicking on 'Claim' button in the 'Claim Earnings' section. Then click on 'Confirm' in the popup.

![image](https://user-images.githubusercontent.com/22425782/74927128-11e0d500-53fd-11ea-8574-cd3b0953a9fa.png)

Then you will observe that the earnings you claimed, got added to your 'Bonded Amount'.

![image](https://user-images.githubusercontent.com/22425782/74927215-3472ee00-53fd-11ea-881b-7e444c9c262f.png)

Now you can use this entire amount to unbond in the next round (a round is approx. 24 hours) itself. This is the whole point of claiming your earnings early. 
_Do take note that in a given round, you can either claim your earnings or unbond, but not both._

10. The next step is to unbond. For this, you'll have to wait at least, for the next round, when you would have received some more earnings. Don't claim these now, to be able to unbond now. _It's worth noting that along with the amount you already have, you can only include your previously claimed earnings, and not the current ones being displayed in the 'Claim Earnings' section. Again, this account is different from the account in the previous screenshots. Do take note of the 'Bonded Amount' and 'Unclaimed Earnings' in the screenshot below._

![image](https://user-images.githubusercontent.com/22425782/74928221-1ad2a600-53ff-11ea-895f-6f639d60eb6b.png)

Now, in some round later on, other than the one in which you had claimed your earnings, under 'What amount would you like to unbond?', enter the amount you would like to unbond (i.e. unstake or like to have inside your address). Click on 'Unbond' button and 'Confirm' in the popup that follows.

![image](https://user-images.githubusercontent.com/22425782/74929112-dd6f1800-5400-11ea-9941-ba2e8e962042.png)

As soon as the above transaction gets confirmed, you would see a row getting added in the 'Withdraw Stake' section, that will allow you finally get your unbonded tokens inside your address. 

![image](https://user-images.githubusercontent.com/22425782/74929411-6b4b0300-5401-11ea-8945-ce11d8452ece.png)

But the catch is, that you can click on 'Withdraw Stake' button (or receive your unbonded amount in your address), only after 7 rounds (including the current round, i.e. approx. 7 days). As soon as your 'Current Round' exceeds the ''Withdraw After Round', the 'Withdraw Stake' button will be undimmed, and you'll be able to receive your unbonded amount (principal + staking rewards) inside your ETH address.

Observe the screenshot below carefully

![image](https://user-images.githubusercontent.com/22425782/74929949-95e98b80-5402-11ea-8af0-b1b0a1a7f43a.png)

The 'Bonded Amount' has been reduced from 3.414.. to 2.419... LPT, and the 'Unclaimed Earnings' became 0. Here, 1 LPT was reduced as it was unbonded, and the increment of 0.005... LPT is due to addition of the unclaimed earnings to the bonded amount. Hence, remember that the earnings you do not claim, directly get bonded to your current orchestrator, when you unbond.








