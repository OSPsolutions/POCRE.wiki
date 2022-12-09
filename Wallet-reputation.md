![pocre-steps wallet](https://user-images.githubusercontent.com/598726/197406621-33f235ca-f791-4275-9a21-a7bf51971231.png)

#
In POCRE a user profile is linked to its crypto wallet, which is a typical [Cardano wallet](https://docs.cardano.org/new-to-cardano/types-of-wallets) address (e.g. our eLearningDAO treasure address `addr1x8dgthgc5tgk9v70jzaesgsexs92yhqfq39gy5vnzyuvssw6shw33gk3v2euly9mnq3pjdq25fwqjpz2sfgexyfcepqsn3r7pu`) able to collect coins, tokens, etc.

The wallet address of the user cannot be publicly exposed because it's hashed (one-way encryption) on DB.

## Wallet reputation stars' based on identification info

* 0 star: anonymous

* 1 star: Name, Surname, e-mail

* 2 stars: Name, Surname, e-mail, phone number

* 3 stars: Name, Surname, e-mail, phone number, basic reputation (at least 1 but less than 10 creations published)

* 4 stars: Name, Surname, e-mail, phone number, verified ID, high reputation (minimum of 10 creations published)

* 5 stars: Jury member

5 stars wallet is only available for jury members and is temporary, for the voting process only.

A jury member is a randomly selected 4 stars wallet user, able to judge and vote for other users' creations in case of litigation.
When a 4 stars user access POCRE and is randomly selected to be a jury, the user will receive a notification and new functions will be available on its panel.

The reason behind the reputation (and so the stars) is mainly related to the time the user has to wait before its creation is fully recognised.

If everything is fine and there are no claims from third users, the wait window is the same as its wallet reputation, however, things can be more tricky (expanding the time window) when outside the happy path.

## Wait window based on wallet reputation

* 0 star: 6 months

* 1 star: 3 months

* 2 stars: 1 month

* 3 stars: 10 days

* 4 stars: 3 days

* 5 stars: Not applicable, jury members cannot add any creation
