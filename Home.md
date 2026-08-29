<p align="center"><img width="640" height="335" alt="preview" src="https://github.com/user-attachments/assets/25a18be7-c74b-48ec-b1a9-1a631faedb40" /></p>
<p align="center">Welcome to the <b>AquilesCore</b> wiki!</p>

**AquilesCore** is a framework for my mods, but hopefully it could also help other modders with their own creations.
## Features
### **Beauty (Pawn)**
<p>It always bothered me how little beauty matters in Rimworld, but I tried to stay away from overpowered mods. Now, the beauty of a pawn wil affect the following stats: Social Impact, Negotation Ability, Conversion Power and TradePriceImprovement, but in a balanced way. Every point of beauty will increase (or decrease if negative) as much as one extra point in Social, which is the relevant skill for all four. Therefore, a beautiful pawn (Beauty: 2) with 8 in Social will have the same bonuses as an ordinary pawn (Beauty: 0) with 10 in Social, for example.</p>

> Opinion offset
<p>In vanilla, beauty moves in a scale of 4(+/-), but the opinion offset is capped at 2. Now it is uncapped at 3(+/-), so the limits for opinion offsets are set in 60/-60. In addition, ugly pawns won't hate each other. The opinion offset between ugly pawns is always zero, no matter the negative value. Convenient for certain xenotypes. All these beauty changes can be toggled off in the mod settings.</p>

### **Body Type Modifiers**
<p>To enhance immersion, Aquiles Core adds balanced stat modifications based on the pawn's body type. Male and Female bodies remain unchanged, adjusting the capabilities and characteristics of pawns with Hulk, Fat and Thin bodies. Any of these three provide distinct advantages and drawbacks. For example, a fat pawn will move slower than others but hit harder on melee, among other changes. Xenotypes can be excluded individually using the mod settings to improve compatibility with mods that add body size genes. All these body type changes can be toggled off in the mod settings.</p>

### **Building (Awakeable)**
<p>A custom comps that allows a building to awake (summon) a creature. The ritual will consume the building but the animal will spawn as a member of the colony. The pawn chosen for the task will be immediately bond to the creature. It was made for AquilesAlchemy mod to awake a golem statue, but it can be used to summon anything. Here is an example:</p>

     <comps>
     <li Class="AquilesCore.CompProperties_AwakeableGolem">
        <PawnKindDef>Aq_FleshGolem</PawnKindDef>
        <minIntellectualSkill>10</minIntellectualSkill> 
        <IconLabel>GolemIconLabel</IconLabel>
        <IconDesc>GolemIconDesc</IconDesc>
        <IconPath>UI/Gizmos/Awake</IconPath>
     </li>
     </comps>

### **Building (FacilityJobBonus)**
<p>A custom comps that allows a linkable to provide a boost for the pawn working at the building connected to it. It inherits from the vanilla CompProperties_Facility, so it also permits to give a bonus for the Workspeed factor of the building, like any regular linkable. Here is an example for the fishing bait box from Aquiles Alchemy. The < statOffsets > is commented out, but present just for explanatory purposes:</p>
     
     <comps>
     <li Class="AquilesCore.CompProperties_FacilityJobBonus">
          <jobStatBonuses>
	      <li>
	      <jobDef>Fish</jobDef>
	         <statOffsets>
		       <FishingSpeed>0.075</FishingSpeed>
               <FishingYield>0.05</FishingYield>
	         </statOffsets>
	      </li>
	      </jobStatBonuses>
          <!--statOffsets>
            <WorkTableWorkSpeedFactor>0.1</WorkTableWorkSpeedFactor>
          </statOffsets-->
	     <maxDistance>5</maxDistance>
	     <maxSimultaneous>2</maxSimultaneous>
     </li>
     </comps>

### **DestroyOnTerrainChange**
<p>A modExtension that allows the immediate destruction of buildings if the terrain under it is not longer valid. For example, in Aquiles Alchemy you can build ice holes only on frozen terrains, like ice or thin ice, so it will be destroyed as soon as the ice melts. A message key can be added for the warning text.

    <ThingDef ParentName="BuildingBase">
      <defName>Aq_IceHole</defName>
      <label>ice hole</label>
      <description>A hole on a frozen surface, used to cut ice blocks.</description>
      [...]
      <modExtensions>
         <li Class="AquilesCore.DestroyOnTerrainChangeExtension">
            <destroyMessageKey>AA.IceHoleDestroyed</destroyMessageKey>
         </li>
      </modExtensions>
    </ThingDef>

### **Dropdown Sorting**
<p>A little QoL feature that sort any dropdown in the Architect menu alphabetically (walls, floors, buildings, etc.). Especially indicated for heavily modded playthroughs and OCD enthusiasts like me.</p>

<img width="720" height="360" alt="DropdownSorting" src="https://github.com/user-attachments/assets/265f41fc-1670-451b-815e-179bef159314" />

### **Fuel Power**
<p>An optional new statBases for anything you might use as fuel, because it shouldn't be the same to fuel a furnace with wood or chemfuel, for instance. It is a multiplier to make some fuels last longer. It can be patched into vanilla resources or directly into new modded ones. Here is an example:</p>

       <Operation Class="PatchOperationAdd">
       <xpath>/Defs/ThingDef[defName="Chemfuel"]/statBases</xpath>
       <value>
           <Aq_FuelPower>1.35</Aq_FuelPower>
       </value>
       </Operation>

<p>Working together with the new Fuel UI it will provide more information. Resources with a FuelPower higher than 1 will be highlighted in green (see picture below) or if lower than 1, they will be shown in red.</p>

### **Fuel UI**
<p>A new UI for any refuelable building (vanilla or modded) that allows to choose a particular fuel and provides extra information, like an icon of what is fueling the building at that moment or some QoL improvements like the possibility of reducing the search radius for better performance or setting a lower limit to force refuelling before it is completely spent. Convenient for crucial power buildings, for example. This feature can be toggled off in the mod settings, in case you have another mod that provides its own fuel UI. In addition, the default fuel search radius can also be set, if activated.</p>

<img width="360" height="360" alt="FuelUI" src="https://github.com/user-attachments/assets/2093a8f1-d54a-450c-b609-6b2ab118b064" />

### **Hediff Remover**
<p>A custom < IngestionOutcomeDoer > that can be set to remove health hediffs or at least reduce the severity to buy some time for the pawn. In the first case, it allows the elimination of hediffs that don't build up with the pass of time, like catatonic breakdowns. For balance reasons, you can set a temporary side effect. For example, in the Rimworld Races-Elves mod, there is a balm that removes a catatonic condition at the expenses of giving a mild side effect for a little more than a day:

     <ThingDef ParentName="Aq_ElvendomDrugBase">
       <defName>Aq_RestorationBalm</defName> 
       <label>restoration balm</label>
       <description>A balsamic ointment made by the Elves that can revive someone catatonic. It causes some mild side effects though.</description>
       [...]	
       <ingestible>
         <outcomeDoers>
         <li Class="AquilesCore.IngestionOutcomeDoer_RemoveHediff">
           <hediffToRemove>CatatonicBreakdown</hediffToRemove>
         </li>
         <li Class="IngestionOutcomeDoer_GiveHediff">
           <hediffDef>Aq_MindConfusion</hediffDef>
           <severity>1.0</severity>
         </li>
         </outcomeDoers>
       </ingestible>
      [...]
     </ThingDef>

<p>A second possibility is to use this hediff remover to create drugs to fight infectious diseases, e.g. plague. It will reduce the severity of the illness by a fixed amount, helping the pawn to fight it. In case the severity reaches zero, the Immunity Gained hediff will appear and the condition will be done. To avoid exploits, like taking several doses in a row, it comes with a 8 hour cooldown, like modern-day antiobiotics, and a recovering hediff if the disease is defeated while the effect is still on the bloodstream. Here is an example of the Rimworld Races-Elves, but on the dark elves side:</p>

     <ThingDef ParentName="Aq_UnderdarkDrugBase">
       <defName>Aq_PlagueVenom</defName>
       <label>anti-plague venom</label>
       <description>A venom for fighting plague outbreaks, if it's not too late. Need to wait 8 hours for taking another dose.</description>
       [...]
       <outcomeDoers>
         <li Class="AquilesCore.IngestionOutcomeDoer_Immunity">
           <hediffToRemove>Plague</hediffToRemove>
           <severityToReduce>0.2</severityToReduce>
           <immunityHediff>
             <hediff>VenomTreated</hediff>
             <durationHours>8</durationHours>
           </immunityHediff>
           <recoveringHediff>
             <hediff>Aq_Convalescent</hediff>
             <durationHours>18</durationHours>
           </recoveringHediff>
         </li>
       </outcomeDoers>
      [...]
     </ThingDef>

### **IngredientValueGetterClass (Mass)**
<p>A custom < IngredientValueGetterClass > that allows recipes to count the total mass of ingredients instead of nutrition or a thing count. Especially indicated for bulk recipes in cooking or cremation. Just make sure to include these two fields in the RecipeDef:</p>

      <ingredientValueGetterClass>AquilesCore.IngredientValueGetter_Mass</ingredientValueGetterClass>
      <allowMixingIngredients>true</allowMixingIngredients>

### **Mineable Extension**
<p>A modExtension that allows to tweak the < mineableScatterCommonality > of ores and stones in each biome separately. Also, it can restrict the resource to tiles with special features like coasts or caves. If the final value for a biome is ≤0, it won't spawn at all. For example, in Aquiles Alchemy coral reefs are impossible to find in cold biomes and only spawn in coastal tiles.

    <ThingDef ParentName="RockBase">
      <defName>Aq_MineableCoral</defName>
      <label>coral reef</label>
      <description>Rock containing bits of coral colonies.</description>
      [...]
      <modExtensions>
        <li Class="AquilesCore.MineableExtension">
            <adjustToMineableScatterCommonality>
              <TropicalRainforest>0.00975</TropicalRainforest>
              <TropicalSwamp>0.00975</TropicalSwamp>
              <AridShrubland>0.013</AridShrubland>
              <BorealForest>-0.02</BorealForest>
              <Tundra>-0.02</Tundra>
              <IceSheet>-0.02</IceSheet>
              <SeaIce>-0.02</SeaIce>
              <GlacialPlain MayRequire="Ludeon.RimWorld.Odyssey">-0.02</GlacialPlain>
            </adjustToMineableScatterCommonality>
            <onlyCoasts>true</onlyCoasts>
            <onlyCaves>false</onlyCaves>
        </li>
      </modExtensions>
    </ThingDef>

### **MouseOver Utility**
<p>Anywhere your mouse pointer might be, it will tell the exact coordinates on the lower left corner of the screen. A little QoL feature activated by default.</p>

<img width="640" height="335" alt="MouseOver" src="https://github.com/user-attachments/assets/a2bec13b-cf1a-4b4a-bfec-8329d3dfcd51" />

### **PlaceWorkers**
<p>AquilesCore provides custom placeWorkers classes to specify where and how buildings can be placed. The first allows the construction on the ocean, and only there. PlaceWorkers need to be linked through the < placeWorkers > tag of the building, like so:</p>

     <placeWorkers>
       <li>AquilesCore.PlaceWorker_OnOceanWater</li>
     </placeWorkers>

<p>A second placeWorker forces a minimum separation of five tiles between identical buildings [same ThingDef]. Normally useful for avoiding exploits. For example, in the Rimworld Cooking Redux mod, shellfish traps must be separated from each other. Like in the previous case, must be linked through the < placeWorkers > tag.</p>

     <placeWorkers>
       <li>AquilesCore.PlaceWorker_PreventPlacingNearIdenticalBuildings</li>
     </placeWorkers>

### **Prevents Infestation**
<p> A modExtension that will make any terrain impervious to infestations or any other event that uses the vanilla infestation mechanic. Especially indicated for vault floors. Just add the following to a TerrainDef:</p>

     <modExtensions>
         <li Class="AquilesCore.PreventsInfestation"></li>
     </modExtensions>
<p>NOTE: It will only protect the tile covered by that floor. The infestation could still be triggered by adjacent non-protected tiles.</p>

### **Regeneration**
<p>A custom hediff comps that allows to heal, cure scars, even regenerate missing limbs. Especially indicated for creating all kinds of medical items, like ointments, philters and potions. Just add it to your HediffDef. For example, in Rimworld Races: Elves mod, the aloe balm can remove scars:</p>

      <comps>
      <li Class="AquilesCore.HediffCompProperties_Regen">
        <regenHoursMin>5</regenHoursMin>
        <regenHoursMax>6</regenHoursMax>
        <regenHealVal>2</regenHealVal>
        <restoreMissingLimbs>false</restoreMissingLimbs>
        <cureScars>true</cureScars>
        <includeBrainScar>false</includeBrainScar>
      </li>
      </comps>

### **Resource Readout**
<p>The resource readout is saved with the savefile, so it remembers which categories are already open when you load the colony.</p>

### **Scenario Parts**
<p>Aquiles Core adds two optional scenario parts available for the player. The first, "Set Tech Level", allows to choose the colony starting tech level regardless of the scenario, from Neolithic to Archotech. The second, "Start with no research", is self-explanatory. Note: researches picked with the "Start with research" scenario part are still granted, so the player can fully customize the amount of starting techs, if any.</p>

### **Secondary Yields**
<p>A modExtension that allows the possibility of a random dual yield either mining, harvesting plants or butchering corpses. If the list consists of more than one item, the game will randomly pick one. The same happens if a category is stated. Here is an example from Aquiles Alchemy for mining granite:</p>

     <Operation Class="PatchOperationAddModExtension"
     <xpath>Defs/ThingDef[@Name="GraniteBase"]</xpath>
     <value>
       <li Class="AquilesCore.SecondaryYieldsExtension">
       <chanceToSpawnSecondaryOutput>0.05</chanceToSpawnSecondaryOutput>
       <yieldOutputThings>
         <li>
           <thingDef>Aq_Bauxite</thingDef>
           <quantityRange>1~3</quantityRange>
         </li>
         <li>
           <thingDef>Aq_Cassiterite</thingDef>
           <quantityRange>1~3</quantityRange>
         </li>
         <li>
           <thingCategory>Aq_UncutGemstones</thingCategory>
           <quantityRange>1~3</quantityRange>
         </li>
       </yieldOutputThings>
       </li>
     </value>
     </Operation>

<p>In the case of harvesting plants or trees with this modExtension enabled, it needs to be fully grown (100%) for SecondaryYields to take effect.</p>

### **Smeltable Extension**
<p> A modExtension that allows multiple products when smelting a resource. The yield is randomly selected from a list where a first mandatory product can be set. Useful for slags or ore smelting. First, the resource must have a < smeltProducts > field to provide a list of possible yields and also a modExtensions to set the conditions. Here is an example from Aquiles Alchemy, a warwalker slag that can be found in debris or deconstructing some ancient junk:</p>

    <ThingDef ParentName="ChunkBase">
      <defName>Aq_SpacerSlag</defName>
      <label>warwalker slag chunk</label>
      <description>A metallic chunk apparently from a space warship. While it's useless in its current form, it can be smelted to recover small amounts of various metals.\n\n&lt;color=#E5E54C&gt;Gameplay effect:&lt;/color&gt; This special slag provides with the same amount of resources than a steel slag chunk, but a random outcome among different metals, all generally used in military buildings; e.g. plasteel, titanium, etc.</description>
      <graphicData>
        <texPath>Things/Item/Chunks/SpacerSlag</texPath>
        <graphicClass>Graphic_Random</graphicClass>
      </graphicData>
      <statBases>
        <Mass>8</Mass>
      </statBases>
      <smeltable>true</smeltable>
      <soundDrop>ChunkSlag_Drop</soundDrop>
      <thingCategories>
        <li>Chunks</li>
      </thingCategories>
      <smeltProducts>
        <Aq_Lead>5</Aq_Lead>
        <Aq_Graphite>5</Aq_Graphite>
        <Aq_Titanium>5</Aq_Titanium>
        <Uranium>5</Uranium>
        <Plasteel>5</Plasteel>
      </smeltProducts>
      <modExtensions>
	  <li Class="AquilesCore.SmeltableExtension">
	    <randomSmeltProductsCount>3</randomSmeltProductsCount>
	    <allowDuplicateItems>True</allowDuplicateItems>
        <!--guaranteeFirstProduct>False</guaranteeFirstProduct-->
	  </li>
      </modExtensions>
    </ThingDef>

<p>The conditions set here are self-explanatory. Note that the < guaranteeFirstProduct > is commented out because "False" is the default value. It is here only for the benefit of the example. After setting up the resource, the next step is to create a proper recipe, always with a < specialProducts > field in order to work.</p>

### **Xenotype Extension**
<p>A modExtension that forbids apparel for any xenotype not present in the list. Other xenotypes can carry or haul the apparel but not wear it. Here is an example from Rimworld Races-Dwarves mod:</p>

     <ThingDef ParentName="ArmorSmithableBase">
     <defName>Aq_DwarvenNobleArmor</defName>
     <label>dwarven noble armor</label>
     <description>Armor used by the dwarven nobility. A fine full plate riveted in gold. Only Dwarves may wear it.</description>
     [...]
     <modExtensions>
       <li Class="AquilesCore.XenotypeExtension">
         <exclusiveXenotypes>
           <li>Aq_Dwarf</li>
         </exclusiveXenotypes>
       </li>
     </modExtensions>
     </ThingDef>

<p>Another use of XenotypeExtension is to create custom organs for some xenotypes. Even a new type of blood. Just add the modExtension to the desired XenotypeDef. For obvious reasons, every new organ or bloodpack will need its own ThingDef. Here is an example from Rimworld Races-Elves. Elves and Dark Elves bleed a special kind of blood that can be harvested the same as hemogen.</p>

     <modExtensions>
       <li Class="AquilesCore.XenotypeExtension">
       <!--overridenSpawnedParts>
         <li>
           <key>Lung</key><value>CustomLung</value>
         </li>
       </overridenSpawnedParts-->
       <customHemogenPack>DE_Blood</customHemogenPack>
       </li>
     </modExtensions>

<p>The < overridenSpawnedParts > is commented out, but present just for explanatory purposes. In this particular case, Elves don't have custom organs.</p>
