![image](https://user-images.githubusercontent.com/598726/197027026-ce4afe1d-c056-4909-af16-fee73d5e6547.png)

In POCRE a user profile is linked to its crypto wallet, which is a typical Cardano wallet address (e.g. our eLearningDAO treasury address addr1x8dgthgc5tgk9v70jzaesgsexs92yhqfq39gy5vnzyuvssw6shw33gk3v2euly9mnq3pjdq25fwqjpz2sfgexyfcepqsn3r7pu) able to collect coins, token, etc. 

The wallet address of the user is never publically exposed because it's not stored but encrypted (by hashing) 

Wallet reputation is the number of stars associated with the user's wallet, from 0 to 5.

A user can be fully anonymous when it has only the wallet address and any form of identification. In this case the anonymous user is allowed to use the platform same as anybody else, but the reputation (stars) associated with its wallet is 0
Now you can get better the image you attached.
Based on the amount of personal info he assign to his profile (wallet), he receive more stars, with the maximum of 4
because 5 starts can be only a jury member and only for short time (randomly)
however you don't have to implement the stars logic at this stage (it can be just dummy logic) but you have to store the stars to the user when he update his wallet profile
so, basic reputation is a 3 stars wallet
high reputation is 4 stars wallet
