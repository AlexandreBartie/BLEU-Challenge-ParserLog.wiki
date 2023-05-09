## Extra Features:

This challenge previews extra features as described below.

* `What is the total health of Black Knight creature?`
* `What is the total damage taken by unknown origins?`

These two features have been implemented but affected the different way of the output views. 

### Total damage taken by unknown origins

In the Player View was added a row that shows exactly the damage by unknown origins in the same moment where shows the total damage and total damage by creatures.

![Screenshot (40)](https://user-images.githubusercontent.com/56951490/236994962-19447dd4-a1a3-4b92-913f-bee4850c5ad7.png)

### Total health of Black Knight creature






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