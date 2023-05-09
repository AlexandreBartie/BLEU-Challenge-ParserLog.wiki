============================================================
## View Creature Spotlight 
============================================================
            Creature Spotlight: cyclop*, dragon*            
------------------------------------------------------------
  Creature Name     DamagePlayer    LostPower  HealedPower
  cyclops                   101        2,080            0
  cyclops smith              29          435            0
  dragon                  2,427       21,821          171
  dragon hatchling            0          760            0
  dragon lord             1,770        4,034          234
------------------------------------------------------------

============================================================
## View Extra Challenge
### Black Knight

In the debug mode it is possible to put a wildcard *Knight*

    {
        var app = new StartApp();
        app.Run("Session-Full.txt", "*Knight*");
    }

The result will be this ...

============================================================
                Creature Spotlight: *Knight*                
------------------------------------------------------------
  Creature Name     DamagePlayer    LostPower  HealedPower
  Black Knight              449        1,800            0
------------------------------------------------------------