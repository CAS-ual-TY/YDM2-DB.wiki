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
**attribute** String // eg. "DIVINE"/"FIRE"/"LIGHT"  
**atk** Integer // -1 represents '?'  
**species** String // "Beast-Warrior"/"Dinosaur"/"Machine"/"Winged Beast"  
**monster_type** ""/"Ritual"/"Fusion"/"Synchro"/"Xyz"/"Pendulum"/"Link"  
**is_pendulum** true/false  
**ability** String // eg. "Toon"/"Spirit"/"Flip"; Not "Tuner" (see below)  
**has_effect** true/false // true = "Effect" type; false = "Normal" type  

### monster_type ""/"Ritual"/"Fusion"/"Synchro"/"Xyz"
**def** Integer // -1 represents '?'  

#### monster_type ""/"Ritual"/"Fusion"/"Synchro"
**level** Integer  
**is_tuner** true/false  

#### monster_type "Xyz"
**rank** Integer  

### monster_type "Link"
**link_rating** Integer  
**link_arrows** Integer // Sum of 2^i with i being the index of the link marker, 0 starting at top left, continuing clockwise (so eg. only top arrow is 2 (2^1), only left arrow is 128 (2^7), both arrows is 130 (2^2 + 2^7 = 2 + 128) etc.)  

### is_pendulum true
**pendulum_text** String  
**pendulum_scale_left_blue** Integer  
**pendulum_scale_right_red** Integer  
