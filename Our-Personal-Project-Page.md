

## This is the Wiki for the TotaliTerranBot version of the UAlbertaBot.

We should probably make this a little less informal if we want to actually use any of its content in a presentation, but for now this is just for us. I wanted something to provide a little direction and unity so it doesn't feel like we are just desperately scraping together various unrelated pieces of code in the hopes of getting a few marks in this project before ultimately limping away with a B- in the course. 

Feel free to edit this to add thoughts and suggestions under the appropriate heading, or create a section if none exist.

### Group Members:

Eric Smith (Yours truly)

Blaz Pocrnja (pronounced Blahge, like the Belagio casino but without the e and the io)

Hugh.. something (His last name might be Boi. His sister knows his last name)
Craig! Its Craig. I found out when sending out that email. Unless of course I sent it to the wrong person.

Julie Wang (I don't have a joke handy, but you looked good in your glasses. We, mostly Blaz, weren't acting weird)

If anybody other than our group is reading this this bot is probably worse than the original so you probably don't want to download it. This statement might be amended when we finish the project in less than a week (basically from scratch hence it probably being bad) if we find out its actually pretty good.
     
## The Project

### Introduction

I like to think of the informal title of our bot's strategy to be the Terran Triple Hardware push. We initially chose to base our bot's strategy in the siege tank push that was already implemented in the ualbertaBot. This proved in it's basic form to be fairly ineffective so we ended up using a combination of all three pieces of Terran factory hardware: Vultures, Goliaths, and Tanks. 

We decided to stick with the tank push even though it turned out to be less than effective at first because when it does get going it takes down the enemy base and units quickly thanks to the high damage output and splash. Besides, tanks are cool.

The tank push strategy has numerous weaknesses but a strong finish if these weaknesses are overcome. Therefore the goal of our project must be to mitigate these weaknesses to improve win rate.

This wiki includes a list of the weaknesses we have found in the default implementation of the ualberta tank push, how we intend to remedy the situation, and what we intend to test the bot against. 

Simulation and statistical analysis will play an important role in this project. The improvement (however marginal) for each weakness will be demonstrated using win rate against the UAlbertaBot. The UAlbertaBot will use one of its already implemented strategies that is relevant to the weakness we are attempting to address; For instance for our weakness against invisible units the UAlbertaBot will use the dark templar rush. 100 games will be played before and after making the improvement

### List of Weaknesses and/or Things to Improve

Please add what you know to this section.

- Rushes (or just anything faster than tanks)
    Zerglings, Marines, Zealots are the primary concerns but most enemy units pose some risk. This nearly always results in a loss and seems to be the most urgent weakness to address. 

    * Our approach to this is to build defenses early game instead of rushing as fast as possible towards tanks. We feel some amount of turtling is a safe move because in the rock paper scissors game that is starcraft (turtle, rush, expand) we feel rushing is the most likely strategy to be implemented by our enemies. This is partly because the base UAlbertaBot is heavily based on an aggressive strategy but also because it would be more difficult to effectively code an expansion strategy. 

This will be tested against each race using its cheapest, earliest produced infantry unit. 

- Aggressive melee units:
    Once a melee unit gets into close range with our tanks they are within the minimum range of a deployed siege tank. This allows these kinds of baddies (most dangerously zealots) to summarily rip our tanks apart.

    * Adding another unit type to support our tanks and target the approaching melee units could greatly reduce our weakness in this area. If given any amount of time to fire on the enemy, tanks have little problem with any ground units. Our choice here was vultures because they are fast, diversify our damage types, and are along a similar build path to the tanks. 

    This will be tested against Protoss zealot rush, it might be tested against Zerglings as well for completeness. 

    note: as long as we're using vultures we may as well have a little fun with them, if we upgrade spider mines and get any vulture passing through or sufficiently near one to lay a mine in these choke points it could add a certain deadliness to enemy advances. 

- Invisible units:
    In its current version the tank build has no defenses against invisible units at all. Dark templars specifically pose a major risk and we expect our win rate against them to be very low. We probably won't do everything listed here but they are all ideas.

    * Our plan to counter this is to get the bot to build the commSat command center add-on and get it to use it to target areas where our units or buildings are being attacked by invisible units so that we can attack them. Secondly to queue construction of science vessels to follow our siege tanks using the Protoss observer manager as a template (this second part might not be needed because it looks like the invisible rush strategy might stop after it knows we can kill invisible units). 
    * I'm also interested to see if we can just make siege tanks target the ground in front of the location of invisible units. 
    * Place detectors at the choke point entrance to the base so our siege tank defenders can target them as the enter.
   We will test improvements here against the UAlbertaBot using a dark templar rush strategy.

   note: I would like to put in a little something that gets the commSat to be used to scout the enemy base to see if they are building air units or future invisible units.

- Air units:
    This is one area where I we we're pleasantly surprised to see that the default implementation of the tank rush didn't fair as poorly as expected. Once air units have been seen the construction queue starts to spam goliaths which take care of any small amount of air units incredibly effectively (we have not seen it pitted against carriers but thankfully carriers are one unit that takes longer to get built than tanks). Even so it would be nice if we could more thoroughly test its effectiveness against enemy air units than if we need to try to preempt mass air rushes that may overwhelm our air defense challenge tanks before being able to switch gears effectively.

    * If we need to use the commSat to see if the enemy is constructing air production buildings rather than wait for the air units to arrive. Then after building a few goliaths switch back if no air units end up getting produced (this is in the case where the air unit building is only made for getting a detector like a science vessel).

    Test against UAlbertaBot mutalisk rush.

Please feel free to add any weaknesses or add to any of the currently listed weaknesses / solutions.

