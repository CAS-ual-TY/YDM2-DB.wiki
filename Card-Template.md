The easiest way to create cards is to just copy a card file of the same card type and adjust it. On this page there is a list of all json attributes.

Key Value-Type

# General
**id** Long // Unique identifier  
**name** String  
**is_illegal** true/false  
**is_custom** true/false // Marks the card as "Custom Card"  
**text** String // Card description  
**images** String[] // Direct links to the card images (jpg or png); array index represents art variant index (ArrayIndex + 1 = Card Art Variant)  
**type** "Monster"/"Spell"/"Trap"  

## type "Spell"
**spell_type** "Normal"/"Field"/"Equip"/"Continuous"/"Quick-Play"/"Ritual"  

## type "Trap"
**trap_type** "Normal"/"Continuous"/"Counter"  

## type "Monster"
**attribute** String // eg. "DIVINE"/"FIRE"/"LIGHT"  
**atk** Integer // -1 represents '?'  
**species** String // eg. "Beast-Warrior"/"Dinosaur"/"Machine"/"Winged Beast"  
**monster_type** ""/"Ritual"/"Fusion"/"Synchro"/"Xyz"/"Pendulum"/"Link" // "" represents Normal or Effect monsters  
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
**link_arrows** String[] // Allowed entries (0-8) are "Top", "Top-Right", "Right", "Bottom-Right", "Bottom", "Bottom-Left", "Left", "Top-Left"  

### is_pendulum true
**pendulum_text** String  
**pendulum_scale_left_blue** Integer  
**pendulum_scale_right_red** Integer  
