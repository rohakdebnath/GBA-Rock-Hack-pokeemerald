# GBA-Rock-Hack-pokeemerald
This is my first major (hardcore infact) attempt at ROM Hacking.
Uses Pret's pokeemerald decomp to alter events in the first city of Pokemon Emerald.
This Hack holds significance since it does not add any additional code block, but rewires the entire sequence of events leading upto the second town, which includes additional lines and
actions for the cute twin kid who usually blocks you from going into grass without any Pokemon. Additional dialogues for Prof. Birch. A small heartwarming event in a mart in Littleroot which 
tests your honesty etc. This event also creates divergent game paths.
The entirity of the modifications are done exclusively in the C language without using any additional tools like Porymap etc. (yes I coded the changes in maps too!)
Rewiring is done instead of creating new instances of the game object (house, person etc) so as to force myself to keep track of the variables used as game states. (Pretty daunting task 
since they have a cascading effect).

To compile the game read Pret's pokeemerald compilation instructions. The game can be played using mGBA (or equiv) or you can burn it into a cartridge and play on a real GBA.
