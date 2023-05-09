This project has 5 unitTesting classes created to validate different levels of ParserLog functionality. I was applied the Xunit library.

The first test level was created to test log pattern recognition and grouping different data.

The second test level envolving to read fake files and verify it is code grouping correctly data in a unique kind of log.

The third level envolving to use real files and apply filters to validate and separeted in different groups of data.

## RecordLogTest 

> The purpose of these test cases is to verify that the code correctly identifies the type of record and extracts parameters from the data.

* Need to identity "PlayerHealedPower" log;
* Need to identity "PlayerLostPower" log;
* Need to identity "PlayerLostPowerByCreature" log;
* Need to identity "PlayerGainedExperience" log;
* Need to identity "PlayerLootedByCreature" log;
* Need to identity "CreatureLostPower" log;
* Need to identity "CreatureHealedPower" log; ([Extra Feature](https://github.com/AlexandreBartie/BLEU-Challenge-ParserLog/wiki/About-Extra-Challenge))

![Screenshot (34)](https://user-images.githubusercontent.com/56951490/236970565-b9720c0a-6f1d-490f-8402-ba705002f4d7.png)

## GroupDataTest 

> The objective of these test cases is to verify that the system knows how to correctly extract the parameters and sum the values in groups.

* Need to check plural and singular nouns;
* Need to put 1 qty when not informed;
* Need to ignore "Nothing" when told;

![Screenshot (35)](https://user-images.githubusercontent.com/56951490/236980160-544625e1-9669-4480-83b1-f6bf9f1a5802.png)

## PlayerViewTest 

> The objective of these test cases is to verify that the system knows how to correctly extract the parameters and sum the values in groups.

* Need to check plural and singular nouns;
* Need to put 1 qty when not informed;
* Need to ignore "Nothing" when told;

![Screenshot (36)](https://user-images.githubusercontent.com/56951490/236980432-aa12df45-8ee4-4d50-9830-571972f5a8be.png)

