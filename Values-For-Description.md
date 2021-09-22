Here there are the Configurations for the values to associate to the attributes of the nen user.

There should be an ID of that attribute (like an enumerator) to immediately pick the attribute that we need.

It also needs a function that needs to be called to evaluate the elements inside the value before having to be calculated.

## Example of Long Description and of Value

**Long Description**: "The nen user can transform the aura in electric waves going in front of the user for {1} meters starting from the hands, dealing {2} electric damage"

**Values** (how to make it is still wip): { "1"; "%TR * %XPA* %COST"} with %TR indicating the Transformation Aura Type efficiency, %XPA the experience of the ability (in a value from 0 o 1?) and %COST the current ability.

Here the list for attribute needed:

NEN Efficiency

- %TR : Transformation efficiency
- %EN : Enanchement Efficiency
- %CO : conjuring efficiency
- %EM : emission efficiency
- %MA : manipolation efficiency

Ability attributes:

- %COST : cost of the ability
- %XPA : experience in the ability [0.1 ,1] (0.1=zero xp, 1 full xp)

Nen User Attributes

 
