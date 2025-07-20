<p align="center"><img width="640" height="335" alt="preview" src="https://github.com/user-attachments/assets/25a18be7-c74b-48ec-b1a9-1a631faedb40" /></p>
<p align="center">Welcome to the <b>AquilesCore</b> wiki!</p>

**AquilesCore** is a framework for my mods, but hopefully it could also help other modders with their own creations.
## Features
### **Beauty (Pawn)**
<p>It always bothered me how little beauty matters in Rimworld, but I tried to stay away from overpowered mods. Now, the beauty of a pawn wil affect the following stats: Social Impact, Negotation Ability, Conversion Power and TradePriceImprovement, but in a balanced way. Every point of beauty will increase (or decrease if negative) as much as one extra point in Social, which is the relevant skill for all four. Therefore, a beautiful pawn (Beauty: 2) with 8 in Social will have the same bonuses as an ordinary pawn (Beauty: 0) with 10 in Social, for example.</p>

> Opinion offset
<p>In vanilla, beauty moves in a scale of 4(+/-), but the opinion offset is capped at 2. Now it is uncapped at 3(+/-), so the limits for opinion offsets are set in 60/-60. In addition, ugly pawns won't hate each other. The opinion offset between ugly pawns is always zero, no matter the negative value. Convenient for certain xenotypes.</p>

### **Biome Condition**
<p>A modExtension that allows to tweak the < mineableScatterCommonality > of ores and stones in each biome separately. Also, it can restrict the resource to tiles with special features like coasts or caves. If the final value for a biome is ≤0, it won't spawn at all. For example, in Aquiles Alchemy coral reefs are impossible to find in cold biomes and only spawn in coastal tiles.

    <ThingDef ParentName="RockBase">
      <defName>Aq_MineableCoral</defName>
      <label>coral reef</label>
      <description>Rock containing bits of coral colonies.</description>
      <graphicData>
        <texPath>Things/Building/Linked/RockFlecked_Atlas</texPath>
        <graphicClass>Graphic_Single</graphicClass>
        <shaderType>CutoutComplex</shaderType>
        <color>(252,90,80)</color>
        <colorTwo>(97,125,72)</colorTwo>
      </graphicData>
      <statBases>
        <MaxHitPoints>1200</MaxHitPoints>
      </statBases>
      <building>
        <isResourceRock>true</isResourceRock>
        <mineableThing>Aq_RoughCoral</mineableThing>
        <mineableYield>40</mineableYield>
        <mineableScatterCommonality>0.02</mineableScatterCommonality>
        <mineableScatterLumpSizeRange>3~6</mineableScatterLumpSizeRange>
        <veinMineable>true</veinMineable>
      </building>
      <modExtensions>
        <li Class="BiomeCondition.MineableExtension">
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
<p>A new UI for any refuelable building (vanilla or modded) that allows to choose a particular fuel and provides extra information, like an icon of what is fueling the building at that moment or some QoL improvements like the possibility of reducing the search radius for better performance or setting a lower limit to force refuelling before it is completely spent. Convenient for crucial power buildings, for example.</p>

<img width="640" height="335" alt="FuelUI" src="https://github.com/user-attachments/assets/7f006206-1516-4d4f-ac91-788087ba4998" />
<p>NOTE: The blue background is from RimThemes mod.</p>

### **HediffRemover**
<p>A custom < IngestionOutcomeDoer > that can be set to remove health hediffs or at least reduce the severity to buy some time for the pawn. In the first case, it allows the elimination of hediffs that don't build up with the pass of time, like catatonic breakdowns. For balance, you can set a temporary side effect. For example, in the Rimworld Races-Elves mod, there is a balm that removes a catatonic condition at the expenses of giving a mild side effect for a little more than a day:

     <ThingDef ParentName="Aq_ElvendomDrugBase">
       <defName>Aq_RestorationBalm</defName> 
       <label>restoration balm</label>
       <description>A balsamic ointment made by the Elves that can revive someone catatonic. It causes some mild side effects though.</description>
       <graphicData>
         <texPath>Things/Item/Drug/RestorationBalm</texPath>
         <graphicClass>Graphic_StackCount</graphicClass>
       </graphicData>
       <statBases>
         <MarketValue>320</MarketValue>
       </statBases>
       <socialPropernessMatters>false</socialPropernessMatters>
       <rotatable>false</rotatable>		
       <ingestible>
         <outcomeDoers>
         <li Class="HediffRemover.IngestionOutcomeDoer_RemoveHediff">
           <hediffToRemove>CatatonicBreakdown</hediffToRemove>
         </li>
         <li Class="IngestionOutcomeDoer_GiveHediff">
           <hediffDef>Aq_MindConfusion</hediffDef>
           <severity>1.0</severity>
         </li>
         </outcomeDoers>
       </ingestible>
       <descriptionHyperlinks>
         <HediffDef>Aq_MindConfusion</HediffDef>
       </descriptionHyperlinks>
       <comps>
         <li Class="CompProperties_Drug">
           <addictiveness>0</addictiveness>
           <listOrder>3587</listOrder>
         </li>
       </comps>
     </ThingDef>

<p>A second possibility is to use HediffRemover to create drugs to fight infectious diseases, e.g. plague. HediffRemover will reduce the severity of the illness by a fixed amount, helping the pawn to fight it. In case the severity reaches zero, the Immunity Gained hediff will appear and the condition will be done. To avoid exploits, like taking several doses in a row, it comes with a 8 hour cooldown, like modern-day antiobiotics, and a recovering hediff if the disease is defeated while the effect is still on the bloodstream. Here is an example of the Rimworld Races-Elves, but on the dark elves side:</p>

     <ThingDef ParentName="Aq_UnderdarkDrugBase">
       <defName>Aq_PlagueVenom</defName>
       <label>anti-plague venom</label>
       <description>A venom for fighting plague outbreaks, if it's not too late. Need to wait 8 hours for taking another dose.</description>
       <graphicData>
         <texPath>Things/Item/Drug/PlagueVenom</texPath>
         <graphicClass>Graphic_Single</graphicClass>
       </graphicData>
       <statBases>
         <MarketValue>315</MarketValue>
       </statBases>
       <socialPropernessMatters>false</socialPropernessMatters>
       <rotatable>false</rotatable>
       <ingestible>
       <outcomeDoers>
         <li Class="HediffRemover.IngestionOutcomeDoer_Immunity">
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
       </ingestible>
       <comps>
         <li Class="CompProperties_Drug">
         <listOrder>3588</listOrder>
         <overdoseSeverityOffset>
           <min>0.01</min>
           <max>0.03</max>
         </overdoseSeverityOffset>
         </li>
       </comps>
     </ThingDef>

### **IngredientValueGetter_Mass**
<p>A custom < IngredientValueGetterClass > that allows recipes to count the total mass of ingredients instead of nutrition or a thing count. Especially indicated for bulk recipes in cooking or cremation. Here is an example from Aquiles Alchemy to cremate all kinds of corpses into compost:</p>

    <RecipeDef ParentName="Aq_CremateBase">
      <defName>Aq_CompostCorpse</defName>
      <label>burn corpse for compost</label>
      <description>Cremate a corpse into compost.</description>
      <allowMixingIngredients>true</allowMixingIngredients>
      <ingredientValueGetterClass>AquilesCore.IngredientValueGetter_Mass</ingredientValueGetterClass>
      <ingredients>
      <li>
        <filter>
          <categories>
            <li>Corpses</li>
          </categories>
        </filter>
        <count>50</count>
      </li>
      </ingredients>
      <products>
        <RawCompost>5</RawCompost>
      </products>
      <fixedIngredientFilter>
        <categories>
          <li>Corpses</li>
        </categories>
        <disallowedCategories>
          <li>CorpsesMechanoid</li>
        </disallowedCategories>
      </fixedIngredientFilter>
      <defaultIngredientFilter>
        <categories>
          <li>CorpsesHumanlike</li>
        </categories>
        <specialFiltersToAllow>
          <li>AllowCorpsesColonist</li>
          <li>AllowCorpsesStranger</li>
        </specialFiltersToAllow>
      </defaultIngredientFilter>
    </RecipeDef>

### **MouseOver Utility**
<p>Anywhere your mouse pointer might be, it will tell the exact coordinates on the lower left corner of the screen. A little QoL feature.</p>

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

### **Smeltable Extension**
<p> A modExtension that allows multiple products when smelting a resource. The yield is randomly selected from a list where a first mandatory product can be set. Useful for slags or ore smelting. First, the resource must have a smeltProducts field to provide a list of possible yields and also a modExtensions to set the conditions. Here is an example from Aquiles Alchemy, a warwalker slag that can be found in debris or deconstructing some ancient junk:</p>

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

<p>The conditions set here are self-explanatory. Note that the guaranteeFirstProduct is commented out because "False" is the default value. It is here only for the benefit of the example. After setting up the resource, the next step is to create a proper recipe, always with a specialProducts field in order to work.</p>

<p>(to be continued...)</p>