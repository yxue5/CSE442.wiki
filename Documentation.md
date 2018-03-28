Project Eroica

Introduction
	Eroica is a 2.5D sidescroller PvP fighting game based on Unreal Engine. The goal is simple, eliminate your opponent's health before he/she eliminates you. The unique part comes in the advanced technical tactics a player can perform that makes matches feel like a sport.
                                 
Getting Started
	Before you get start, make sure you have Visual Studio and Unreal Engine installed in your work station.
Fetch the entire source from https://github.com/yxue5/CSE442 and extract it.
Here is the directory structure that you should see in ‘ProjectEroica/’:
‘Config/’:
#Contains all of the object and variable default values.
			‘Content/’:  
#Contains all the assets for the base                                                                engine. This includes map, skeleton, mesh and animation blueprints for character.
‘Source/’:	
#Source code for ProjectEroica contains all the codes about functionality of the character and game.
			‘ProjectEroica.uproject’	
#Execute file of ProjectEroica.

Right click the ‘ProjectEroica.uproject’ file and select “Generate Visual Studio project files”. Now you will see a ‘ProjectEroica.sln’ show up on your current directory. Then open ‘ProjectEroica.sln’ by Visual Studio and build it. After this, you will be able to open ‘ProjectEroica.uproject’ by Unreal Engine.
To play the game, simply click the triangle button and then you can start the game.
Play Instruction:
Attack Skill: If your MP bar is at least 1/5 full you can MP Skill
			Dash: Double tap left or right
Jump: Press up to jump up, press down move to the lower platform
			Walk: Press/Hold left or right

To add the function to our project, you can either choose to use C++ or use blueprint. Create the file by clicking the green button “Add New” at ‘Content Browser’, and save it in right directory.
				
Source Tree Overview
‘ProjectEroica/Config’
‘DefaultEditor.ini’, ‘DefaultEngine.ini’:
#Contains the default collision values, default game mode, default map and their parameter values.
‘DefaultGame.ini’:
#Stores project ID.
‘DefaultInput.ini’:
		#Stores default scale parameter.

Contains all the C++ Code for the project
2. ‘ProjectEroica/Source/’
‘ProjectEroica/’:
	#Generating the functionalities

2.1 ‘ProjectEroica/Source/ProjectEroica’:
	‘AnimInstanceKisa.cpp’, ‘AnimInstanceKisa.h’:
#In AnimInstanceKisa, the method is used to add sound while idle jump and land and playing attack combo. If the starting state and final state is different, then we play the sound. Otherwise, no sound is playing. If the final state is Dash, then play the Dash sound. If the starting state is Jump and the Final state is Land, then we play Land sound. If the final state is BaseCombo, then play BaseCombo sound. If the final state is DashAttack, then we play the DashAttack sound. The Animation Blueprints is inherricent from the AnimInstanceKisa.cpp.

‘AttackHandler.cpp, ‘AttackHandler.h’:
#In AttackHandler, the initialize method defines the damage for each attack combo, and the DetermineAttack method determines the attack type. In the initialize method , if attack type name is one of BaseComo1, Dash Attack and JumpAttack, we set the values for stunDuration, damage, hitType and attakcDuration for every attack type. In the DetermineAttack method, we check the current state if it is one of dash, idle and jump to figure out the attack type.

‘CharacterStats.cpp’, ‘CharacterStats.h’:
#In CharacterStats, there are four methods to set up the character stats. Firstly, in UCharacterStats, we set the default values for character's properties, such as max health, max mana, health regeneration and mana generation. In UpdateStats method, we set the timer to update the date for health regeneration and mana regeneration. In HpPercent method, we use current health divided by maximum health to calculate the health percent. In MpPercent method, we do the same calculation to figure out the mana percent.

‘PassablePlatform.cpp’,‘PassablePlatform.h’:
#In PassablePlatform, we have two main methods, OnBoxEndOverlap and OnBoxBeginOverlap. In OnBoxBeginOverlap method, we deal with two different situations. The first situation is when the actor is just above plat, then we make the plat solid. The second situation is when the actor is below plat and up was just pressed, then we set the plat to be not solid. The OnBoxEndOverlap method is to deal with the situation when the character and plat stop overlapping. In this scenario, the plat goes back to overlapping the character instead of being solid.

‘ProjectEroica.Build.cs’:
#In ProjectEroica.Build cs, it declares a class reading from the TargetRules base class, and sets properties controlling how it should be built from TargetRules class.
‘ProjectEroica.cpp’, ‘ProjectEroica.h’:
#In ProjectEroica, it implements the primary game module for project.
‘ProjectEroicaGameModeBase.cpp’, ‘ProjectEroicaGameModeBase.h’:
#In ProjectEroicaGameModeBase, it has a method called AProjectEroicaGameModeBase, which sets default pawn class to our blueprinted character.
‘TP_SideScrollerCharacter.cpp’, ‘TP_SideScrollerCharacter.h’:
#Create a camera and attach to boom; create attack component and configure character movement, also handles what happened when a character is hit by an attack. 
‘TP_SideScrollerGameMode.cpp’, ‘TP_SideScrollerGameMode.h’:
#In TP_SideScrollerGameMode, it has a method called ATP_SideScrollerGameMode, which sets default pawn class to our blueprinted character.
‘Weapon.cpp’, ‘Weapon.h’:
#Set weapon component by setting weapon owner, weapon dmg handler and weapon hit type including stun duration. 


3. ‘ProjectEroica/Content’
‘Art_Assests/’:	
#Art assets displays the Kisaskeleton, KisaSkeletion mesh, blueprints animations for character. KisaSkeleton is a digital hierarchical framework that is used to define bones or joints in a character and in many ways mimics a real biological skeleton. KisaSkeleton Mesh displays a set of polygons and a hierarchical set of interconnected bones.  Animation Blueprint is a specialized Blueprint that controls the animation of a Skeletal Mesh. Graphs are edited inside of the Animation Blueprint Editor, where you can perform animation blending, directly control the bones of a Skeleton, or setup logic that will ultimately define the final animation pose for a Skeletal Mesh to use per frame.
      ‘Blueprints/’:		
#The Animation Blueprint is inherent from the AnimInstance. In Blueprints, it contains Character Blueprints, PassablePlatform Blueprints, Weapon Blueprints, and Enemy Blueprints. The character blueprints has two inputs, damage type and damage. When there is any damage attacking to the character, create a damage widget, set the float damage and target, and then add to the view port. Finally, play the Damage UI animations. The passable blueprints makes the character be able to jump through the board. The enemy blueprints contains an AI Bot. When enemy hits the character, character’s health bar will decrease. When enemy gets hit, then enemy health bar will decrease.
‘Geometry/Meshes/’	:
#Meshes are made up of two parts: A set of polygons composed to make up the surface of the Skeletal Mesh, and a hierarchical set of interconnected bones which can be used to animate the vertices of the polygons.
‘Mannequin/’:
#Mannequin contains of the art assets and blueprint file for character design. Basically Mannequin is a skeleton compatible with animation retargeting, it contains material IDs for each part of the model, allowing for easy colorization to create identifiable enemies, factions, team colors.
‘UI/’:			
#In UI, it contains HUD UI and Damage UI. The HUD UI display the player hp and mp as well as the enemy hp and mp. The player HP and MP is tied to be getplayerMP and get getplayerHP functions. The enemy MP and HP is tied to the getEnemyMP and get EnemyHP functions. The Damage UI displays the amount of the damage of a player takes once that player has been successfully attacked. The amount of damage displayed is tied to getDamage function.
‘Map_Assets/’:
#The Map Asset has Blueprint, Materials, Mesh, Texture, Shipmap.umap, and Shipmapbuildata.uasset. The blueprint contains all the actor blueprints used in the ship map, such as gear rotation. The gear in shipmap can rotate 360 degree clockwise automatically. Material contains all of the materials to build the ship map, such as gear, board, ship body and ocean. Mesh contains all of the mesh assets used in map. Texture contains image assets used in material to apply to surfaces. ShipMap.umap is the functionality that we can click to open shipmap. Shipmap-builddata build data for shipmap.
	
	
3.1 ‘ProjectEroica/Content/Art_Assests/’
‘Animations/’:
#Displays lots of animations that character can move and attack, such as basic attack combo animation, air knock down animations. , 
‘Beta_HighLimbsGeo	SG2.uasset/’:
#Contains normal colors roughness, which will frequently be mapped on your objects in order to add the most physical variation to the surface.
‘Beta_Joints_MAT_uasset/’:
#Contains normal colors roughness, which will frequently be mapped on your objects in order to add the most physical variation to the surface.
‘BP_Anima2.uasset/’:
#Take in data from other sources, and then translating those into variable updates that can be used in the AnimGraph.
‘KisaSkeleton.uasset/’:
#Drives animation by associating bone (joint) data to animation tracks.
‘KisaSkeleton_Mesh.uasset/’:
#Contains a piece of geometry that consists of a set of polygons 
‘KisaSkeleton_Physics.uasset/’:
#Manipulate Physics Assets for Skeletal Meshes.
‘KisaSkeletnRig.uasset/’:
#Comprehensive toolset that takes a character through skeleton creation, skeleton placement, and rig creation

		3.1.1 ‘Animations/Retargeting’:
#A feature that allows animations to be reused between characters that do not share the same Skeleton asset
		3.1.2 ‘Animations/AirKnockdown_Anim.uasset’:
#Contains the animation that Character knocks down from air
		3.1.3 ‘Animations/BaseCombo_Anim.uasset’:
#Contains the animation of Character’s base combo
		3.1.4 ‘Animations/DashStabUnreak.uasset’:
#Contains the dash animation 
		3.1.5 ‘Animations/FlashStep_Anim.uasset’:
#Contains the fast step animation 
		3.1.6 ‘Animations/Idle_Anim.uasset’:
#Contains the idle animation 
		3.1.7 ‘Animations/IdleTransitions2_Anim1.uasset’:
#Contains the idle transitions animation 		
            3.1.8 ‘Animations/IdleTransitionsUnreal_Anim.uasset’:
#Contains the idle transition unreal animation 
		3.1.9 ‘Animations/Jump_Anim.uasset’:
#Contains the jump animation 
		3.1.10 ‘Animations/JumpAttackRetargeted_Anim.uasset’:
#Contains the animation that character jumps and attacks at the same time
		3.1.11 ‘Animations/Kisa_ReverseAtk1.uasset’:
#Contains the reverse attack animation 
		3.1.12 ‘Animations/KisaIdle_Animm.uasset’:
#Contains the Kisa idle animation
		3.1.13 ‘Animations/MoonSlash_Anim.uasset’:
				#Contains the moon slash animation
		3.1.14 ‘Animations/SamuraiRunRetargeted_Anim.uasset’:
#Contains the samurai run animation 
		3.1.15 ‘Animations/SpawnUnreal_Anim.uasset’:
#Contains the spawn animation
		3.1.16 ‘Animations/StaDown_Anim.uasset’:
#Contains the down animation 
		3.1.17 ‘Animations/TripleSlash_Anim.uasset’:	
#Contains the triple slash animation 
		3.1.18 ‘Animations/Victory_Anim.uasset’:
#Contains the victory animation 
		3.1.19 ‘Animations/Walk_Anim.uasset’:
#Contains the walk animation 

Contains the visually scripted blueprint code for our game
3.2 ‘ProjectEroica/Content/Blueprints/’
	‘GameMode/’:
		#Set the game mode as BP_EroicaGameMode
	‘BP_EroicaGameMode.uasset/’:
		#Create game mode BP_EroicaGameMode
	‘BP_MyCharacter.uasset/’:
		#Create Character BP_MyCharacter
	‘BP_PassablePlatform.uasset/’:
		#Create BP_PassablePlatform 
	
3.2.1 ‘ProjectEroica/Content/Blueprints/GameMode’
	‘BP_EroicaGameMode.uasset/’:

3.3 ‘ProjectEroica/Content/Geometry/Meshes/’
	‘1M_Cube.uasset’:
			#Contains the cube for building the basic map
‘1M_Cube_Chamfer.uasset’:
		#Contains the cube for building the basic map
‘CubeMaterial.uasset’:
  			#Contains the material for cube 
‘TemplateFloor.uasset’:
		#contains the material floor for the map

3.4 ‘ProjectEroica/Content/Mannequin/’
	‘Animation/’:
#Contains all the basic animations for characters comprised of several Animation Tools and Editors which mixes skeletal-based deformation of meshes with morph-based vertex deformation to allow for complex animation 
‘Character/’:
		#Contains mesh, material and texture for character

		3.4.1 ‘ProjectEroica/Content/Mannequin/Animation/’:
				3.4.1.1 ‘ProjectEroica/Content/Mannequin/Animation/ThirdPerson_AnimBP.uasset’:
				#Set up the animations blueprints for character
		3.4.1.2 ‘ProjectEroica/Content/Mannequin/Animation/ThirdPerson_IdleRun_2D.uasset’:	
#Contains the character’s animation from idle to run animation		  
			3.4.1.3 ‘ProjectEroica/Content/Mannequin/Animation/ThirdPerson_Jump.uasset’:
#Contains the character’s animation from jump start to jump loop, and finally to jump end animation
			3.4.1.4 ‘ProjectEroica/Content/Mannequin/Animation/ThirdPersonIdle.uasset’:
				#Contains the basic idle animation of the character
			3.4.1.5 ‘ProjectEroica/Content/Mannequin/Animation/ThirdPersonJump_End.uasset’:
				#Contains the basic jump end animation of the character
3.4.1.6 ‘ProjectEroica/Content/Mannequin/Animation/ThirdPersonJump_Loop.uasset’:
	#Contains the basic jump loop animation of the character
3.4.1.7 ‘ProjectEroica/Content/Mannequin/Animation/ThirdPersonJump_Start.uasset’:
	#Contains the basic jump start animation of the character
3.4.1.8 ‘ProjectEroica/Content/Mannequin/Animation/ThirdPersonRun.uasset’:
	#Contains the basic run animation of the character
3.4.1.9 ‘ProjectEroica/Content/Mannequin/Animation/ThirdPersonWalk.uasset’:
	#Contains the basic walk animation of the character

		3.4.2 ‘ProjectEroica/Content/Mannequin/Character/’
			‘Materials/’:
#applied to a mesh to control the visual look of the scene.
			‘Mesh/’:
#Contains a piece of geometry that consists of a set of polygons
			‘Textures/’:
#Contains images that are used in Materials

					3.4.2.1 ‘ProjectEroica/Content/Mannequin/Character/Materials/’:						    3.4.2.1.1 ‘ProjectEroica/Content/Mannequin/Character/Materials/MaterialLayers’:
 3.4.2.1.1.1 ‘MaterialLayers/ML_GlossyBlack_Latex_UE4.uasset’:		#Contains material functions that can be save in package and reused in multiple materials
	3.4.2.1.1.2 ‘MaterialLayers/ML_Plastic_Shiny_Beige uasset’:
#Contains material functions that can be save in package and reused in multiple materials
	3.4.2.1.1.3 ‘MaterialLayers/ML_Plastic_Shiny_Beige_LOGO.uasset’:
#Contains material functions that can be save in package and reused in multiple materials
      3.4.2.1.1.4 ‘MaterialLayers/ML_Softmetal_UE4.uasset’:
#Contains material functions that can be save in package and reused in multiple materials	
    3.4.2.1.1.5 ‘MaterialLayers/T_ML_Aluminium01.uasset’:
                                      #Contains image that can be used in materials
    3.4.2.1.1.6 ‘MaterialLayers/T_ML_Aluminium01_N.uasset’:
 					 #Contains image that can be used in materials
    3.4.2.1.1.7 ‘MaterialLayers/T_ML_Rubber_Blue_01_D_uasset’:
 					 #Contains image that can be used in materials
    3.4.2.1.1.8 ‘MaterialLayers/T_ML_Rubber_Blue_01_N_uasset’:
 					 #Contains image that can be used in materials

 3.4.2.1.2 ‘ProjectEroica/Content/Mannequin/Character/Materials/Main_Body’:
		 #Contains the materials for main body of the character

 3.4.2.1.3 ‘ProjectEroica/Content/Mannequin/Character/Materials/ChestLogo’:
		 #Contains the materials for chest logo of the character

    3.4.2.2 ‘ProjectEroica/Content/Mannequin/Character/Mesh/’:
	3.4.2.2.1 ‘Mesh/SK_Mannequin.uasset’:
			 #Contains the basic skeleton mesh for character
	3.4.2.2.2 ‘Mesh/SK_Mannequin_PhysicsAsset.uasset’:
			 #Contains the basic physics asset for character
	3.4.2.2.3 ‘Mesh/SK_Mannequin_Skeleton.uasset’:
	           #Contains the skeleton for the character	

	3.4.2.3 ‘ProjectEroica/Content/Mannequin/Character/Texture/’:
	3.4.2.3.1 ‘Texture/UE4_LOGO_CARD.uasset/’:
			 #Contains UE4 logo texture
    3.4.2.3.2 ‘Texture/UE4_Mannequin_normals.uasset/’:
			 #Contains UE4 normal mannequin texture
    3.4.2.3.3 ‘Texture/UE4_Mannequin_MAT_MASKA.uasset/’:
			 #Contains UE4 MAT_MASKA mannequin texture
    3.4.2.3.4 ‘Texture/UE4Man_Logo_N.uasset/’:
			 #Contains UE4 mannequin logo texture 

3.5 ‘ProjectEroica/Content/SideScrollerCPP/’
	‘Blueprints/’:
#Contains advanced mechanics like cover system and robust AI. 
	‘Maps/’:
		#Contains side scroller  example map 
	
Contains the UI for the game
3.6 ‘ProjectEroica/Content/UI/’
Here you will find the HUD UI and the Damage UI

3.7 ‘ProjectEroica/Content/Map_Assets/’
	‘BGM’:
			#Contains sound assets used in Ship map
	‘Blueprint/’:
			#Contains all of the actor blueprints used in Ship map.
	‘Materials/’:
			#Contains all of the materials needed to use for Ship map 
	‘Mesh/’:
#Contains all of the mesh assets used in map.
	‘Texture/’: 
#Texture contains images assets used in material to apply to  surfaces or drawn onscreen by the HUD
	‘ShipMap.umap/’:
			#Click to open ShipMap.
	‘ShipMap_BuiltData.uasset/’:
			#Build data for ShipMap.

	3.7.1 ‘ProjectEroica/Content/Map_Assets/Blueprint/’
	      ‘Gear1.uasset’: 
#Contains animation of gear that can rotate 360 degree 
		‘Gear2.uasset’:
			#Contains animation of gear that can rotate 360 degree
		‘GearBoard.uasset’:
#Contains collision setting and animation of gear board for the ship board
		‘Ocean.uasset’:
			#Contains animation of the 3D ocean with wave 
		‘PassibleLowerBoard.uasset’
#Contains collision setting of lower ship board, inherited from PassiblePlatform.cpp.
		‘PassiblePlatformTop3.uasset’
#Contains collision setting of roof 3,inherited from PassiblePlatform.cpp.
		‘PassiblePlatformUpperBoard.uasset’
#Contains collision setting of Upper ship board, inherited from PassiblePlatform.cpp.
		‘PassibleTop1.uasset’
#Contains collision setting of roof 1,inherited from PassiblePlatform.cpp.
		‘PassibleTop2.uasset’
#Contains collision setting of roof 2,inherited from PassiblePlatform.cpp.
		‘ShipBody.uasset’:
#Contains animation of the ship body which is the place that character can move around and fight
‘ShipParts1.uasset’:
	#Contains animation of base of the ship 
‘ShipParts2.uasset’:
#Contains animation of racks of the ship
		‘ShipParts3.uasset’:
#Contains animation of deck of the ship

	3.7.2 ‘ProjectEroica/Content/Map_Assets/Materials/’
		‘M_Board.uasset’:
			#Contains the deck material that character can stand on and across
‘M_Gear.uasset’:
	#Contains the gear material on the ship 
‘M_Ocean.uasset’:
	#Contains the ocean material at the bottom of the ship map
‘M_ShipBody.uasset’:	
	#Contains the ship body material over the ocean 
‘M_Stand.uasset’:
‘M_Top.uasset’:
		
	3.7.3 ‘ProjectEroica/Content/Map_Assets/Mesh/’
		‘GearBoard.uasset’
		‘LowerBoard.uasset’
‘UpperBoard.uasset’
		‘Ship_Circle.uasset’
‘Ship_Circle_002.uasset’
‘Ship_Cube_000.uasset’
‘Ship_Cube_003.uasset’
‘Ship_Cube_005.uasset’
‘Ship_Cube_006.uasset’
‘Ship_Cube_007.uasset’
‘Ship_Cube_013.uasset’
‘Ship_Cube_014.uasset’
‘Ship_Cube_015.uasset’
‘Ship_Cube_019.uasset’
‘Ship_Cylinder_004.uasset’
‘Ship_Cylinder_005.uasset’
‘SM_Water_Plane.uasset’
‘Top1.uasset’
‘Top2.uasset’
‘Top3.uasset’

3.7.4 ‘ProjectEroica/Content/Map_Assets/Texture/’
	‘T_Ocean_Cubemap.uasset’
	‘T_Ocean_EdgeFoam.uasset’
	‘T_Ocean_Foam.uasset’
‘T_Ocean_Waves_Shore.uasset’:
‘T_Ocean_Waves_Shore_Normals.uasset’
‘T_Ocean_Waves01.uasset’
‘T_Ocean_Waves01_Normals.uasset’
‘T_Ocean_Waves02.uasset’
‘T_Ocean_Waves02_Normals.uasset’

3.7.5 ‘ProjectEroica/Content/Map_Assets/BGM/’
	‘OceanSound.uasset’
	‘OceanSound_Cue.uasset’
		#Play the sound while game start in ShipMap.

