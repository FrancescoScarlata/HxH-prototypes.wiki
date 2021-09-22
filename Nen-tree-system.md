Here we'll talk about the 6 types of nen, and avoid for now the 4 basic stages to reach it. You can read more about nen here on this very good [WikiPage](https://hunterxhunter.fandom.com/wiki/Nen).

After the premise with the info taken from the anime, I'll add here my choices on how design that system.

## Nen premise

To use NEN abilities, a person needs to use the aura, that is on a finite amount. More infos [Here](https://github.com/FrancescoScarlata/HxH-prototypes/wiki/NenUser)

There are 6 types of nen (or types of aura):

- enanchment (rafforzamento)
- trasmutation (trasformazione)
- conjuraction (concretizzazione)
- specialization (specializzazione, **this will be ignored because it follows different rules** )
- manipulation (manipolazione)
- emission (emissione)


![Nen Types](https://static.wikia.nocookie.net/hunterxhunter/images/d/df/Nen_Types_Diagram.svg/revision/latest?cb=20170603225800)

_(Figure 1: the Exagon with the 6 types of nen)_

Each person has a main Nen type that can use to the full potential. The other types instead are used with a lesser potential, with an efficiency that goes down the further the type is to the main ability.

![Conjuration Efficiency](https://static.wikia.nocookie.net/hunterxhunter/images/2/26/Conjurer_Diagram.svg/revision/latest?cb=20190629060430)
![Nen efficiency differences](https://static.wikia.nocookie.net/hunterxhunter/images/b/bf/Nen_Level%2C_Force%2C_and_Accuracy_%282%29.png/revision/latest?cb=20190630111102)

(Figure 2: the fall off efficiency of the other types of nen (starting from a conjuration main)


To improve a type of nen, the person has to practice that type of nen. He/she/they can improve alone by using an ability of that type.

The experience of a type of nen follows the same rules, where a better efficiency leads to less experience spent on that type of nen.

So, if a NEN user Is an enhancer, to get to level 2 on enhancement needs X points, but to get level 2 on emission it needs 1/(1-0.6)X = 4X experience points.


## Design choices

Here I'll put the design informations about the tree system, the attributes of each node and how this might work (level up etc are not considered for now)

### The tree structure

It would be nice to show it as the Exagon in the anime, with each type of aura growing from the specific basic ability of level 1. To show them in a kind of hierarchy (like the six type as buttons that can clicked and only then it expands to the tree of that type of aura.


### The node element

Each node needs to give informations about the ability, the cost to use it (that will also be the output at full xp on the skill and at 100% proficiency on the aura type).

The attributes that each ability should have are: 

- A short description of what it does (no values)
- A long description (with values to be replaced)
- [The Values](https://github.com/FrancescoScarlata/HxH-prototypes/wiki/Values-For-Description) (that can vary)
- the cost of aura of the ability
- type of nen used
- current xp with the ability (with inside levels maybe?)
- minimal level of that type of nen for this ability to be used
- a gif showing the basic functionality of the ability (i.e. , to say that an ability can put nen on a weapon, it can show a weapon having the nen glow when activated etc)
-icons of the ability (maybe 2 per each ability? The not full and full xp ability)
- if the ability is active, passive or toggle?


### phrases for How the system should work

- Until the specific level is reached, the player cannot use the ability.
- Once the ability is unlock, the player can use the ability, but from xp 0 (for the ability). The player will have to use the ability to improve and be more effective (getting XP).
- an ability can't be used if the Actual aura power is lower than its cost. (But it can maybe picked up? In that case this part can be dealt after
- the current expertise on the ability is shown as a value between 0.1 and 1 (calculated as current XP /max xp for the ability). a function will check if the value is below 0.1 and return 0.1 in this case.

***

### Design questions: 
- A tutor may help by giving tips? (Maybe only they can show the falloff, so the person needs to go to them to see the improvements, but this seems clunky)
- how the experience points will influence the gameplay and the way to play?
- with the experience points per each ability that changes the output, how will that impact the choices of the player? Will he get annoyed to face to Practice it all over again? Or will it be just a minor ability that he uses from time to time with the other abilities? This also depends on the number of abilities actually usable (I'd imagine around 5, 6. How those will be picked up will be a very late discussion.

