Key Value-Type

# General
**name** String  
**id** Long // Unique id  
**is_illegal** true/false  
**is_custom** true/false  
**text** String  
**type** "Monster"/"Spell"/"Trap"  

## type "Spell"
**spell_type** "Normal"/"Field"/"Equip"/"Continuous"/"Quick-Play"/"Ritual"  

## type "Trap"
**trap_type** "Normal"/"Continuous"/"Counter"  

## type "Monster"
**attribute** "DARK"/"DIVINE"/"EARTH"/"FIRE"/"LIGHT"/"WATER"/"WIND"  
**atk** Integer  
**species** "Aqua"/"Beast"/"Beast-Warrior"/"Creator-God"/"Cyberse"/"Dinosaur"/"Divine-Beast"/"Dragon"/"Fairy"/"Fiend"/"Fish"/"Insect"/"Machine"/"Plant"/"Psychic"/"Pyro"/"Reptile"/"Rock"/"Sea Serpent"/"Spellcaster"/"Thunder"/"Warrior"/"Winged Beast"  
**monster_type** ""/"Ritual"/"Fusion"/"Synchro"/"Xyz"/"Pendulum"/"Link"  
**is_pendulum** true/false  
**ability** "Toon"/"Union"/"Spirit"/"Gemini"/"Flip"  
**has_effect** true/false // true = "Effect" type; false = "Normal" type  

### monster_type ""/"Ritual"/"Fusion"/"Synchro"/"Xyz"
**def** Integer  

#### monster_type ""/"Ritual"/"Fusion"/"Synchro"
**level** Integer  
**is_tuner** true/false  

#### monster_type "Xyz"
**rank** Integer  

### monster_type "Link"
**link_rating** Integer  
**link_arrows** Integer // Sum of 2^i with i being the index of the link marker, 0 starting at top left, continuing clockwise (so eg. top arrow is 1, left arrow is 7 etc.)  

### is_pendulum true
**pendulum_text** String  
**pendulum_scale_left_blue** Integer  
**pendulum_scale_right_red** Integer  



Display Order:  

<Species>  
Ritual / Fusion / Xyz / Synchro  
Pendulum  
Toon / Union / Spirit / Gemini / Flip  
Tuner  
Effect / Normal  

