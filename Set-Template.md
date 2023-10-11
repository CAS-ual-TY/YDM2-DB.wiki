The easiest way to create sets is to just copy a set file with similar pull-ratios and adjust it. On this page there is a list of all json attributes.

Note: If `type` is "Sub-Set", the json attributes `name`, `date`, `image` are NOT needed. These are used when `pull_type` is "composition" (explained below).

## 1. Json Keys and Values
`name` String  
`code` String // eg. "LOB", "BLVO"; Set-code, must be unique  
`type` String/"Sub-Set" // eg. "Booster Pack (Series 11)"; Set-type, this is just used as subtitle and for searching and has no other functional impact unless it is set to "Sub-Set" (see above)  
`date` DD-MM-YYYY String // eg. "04-02-2021"  
`image` String // Direct link to the set image (jpg or png)  
`text` String // Card description; may contain escaped newline-symbols (\n) and escaped '"' (\") symbols.  
`pull_type` "distribution"/"composition"/"full" // How cards are pulled; "distribution" allows customization of pull-ratios, slots, etc.; "composition" makes you define and open a bunch of sub-sets that you get within this set; "full" makes you pull all cards listed in this set  

#### 1.1. If `pull_type` "distribution"
`distribution` String // eg. "booster_pack_without_rare_with_starlight_rare"; The name of the distribution to use  
`cards` CardEntry[] // All cards of this set; Format is defined below  

##### `CardEntry` json element type
`id` Long // The id of the card  
`code` String // eg. "LOB-001"; The code the card gets if pulled from this set; This is just used as subtitle and for searching and has no other functional impact  
`rarity` String // The rarity of this card; This affects rarity overlays when inspecting the card  
`image_index` Integer // The image variant to use  

#### 1.2. If `pull_type` "composition"
`sub_sets` String[] // eg. "BP01_1"; The codes of the sub-sets to use; If they are of type "Sub-Set" their cards will be immediately shown when opening this set; If they are not of type "Sub-Set" you will get that set unopened inside of this set  
