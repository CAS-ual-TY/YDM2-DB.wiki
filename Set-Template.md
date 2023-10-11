The easiest way to create sets is to just copy a set file with similar pull-ratios and adjust it. On this page there is a list of all json attributes.

## 1. Json Keys and Values
`name` String  
`code` String // eg. "LOB", "BLVO"; Set-code, must be unique  
`type` String // eg. "Booster Pack (Series 11)"; Set-type, this is just used as subtitle and for searching and has no other functional impact  
`date` DD-MM-YYYY String // eg. "04-02-2021"  
`image` String // Direct link to the set image (jpg or png)  
`text` String // Card description; may contain escaped newline-symbols (\n) and escaped '"' (\") symbols.  
`pull_type` "distribution"/"composition"/"full" // How cards are pulled; "distribution" allows customization of pull-ratios, slots, etc.; "composition" makes you define and open a bunch of sub-sets; "full" makes you pull all cards listed in this set  

#### 1.1. If `pull_type` "distribution"
`distribution` String // eg. "booster_pack_without_rare_with_starlight_rare"; The filename (without the file-ending) of the distribution to use  
`cards` CardEntry[] // All cards of this set; Format is defined below  

### `CardEntry` type
`id` Long // The id of the card  
`code` String // eg. "LOB-001"; The code the card gets if pulled from this set; This is just used as subtitle and for searching and has no other functional impact  
`rarity` String // The rarity of this card; This affects rarity overlays when inspecting the card  
`image_index` Integer // The image variant to use  

#### 1.2. If `pull_type` "composition"
`sub_sets` String[] // eg. "BP01_1"; The codes of the sub-sets to use (these sub-sets do not require a name, date, or image)  
