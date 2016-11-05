#Design notes about the Video Game

## Video Game Name
To be defined

## Theme:
Game based Tower Defense. In our case, the [tower defense](https://en.wikipedia.org/wiki/Tower_defense) is the building [Edifici Històric of the Universitat de Barcelona](https://ca.wikipedia.org/wiki/Edifici_hist%C3%B2ric_de_la_Universitat_de_Barcelona), in Plaça Universitat, Barcelona.

#### Attack Units
*  Professor - paper with F written on it (Melee) (Hight HP, Medium Speed,High Attack,High Cost)
*  Manifestant - Banner (pancarta) (Melee) (Low HP,High Speed,High Attack,Low Cost)
*  Angry Student - iPhone (Ranged) (High Speed Low HP, Medium Atack,Low Cost)
*  Freshman - Calculator  (Ranged) (Low  Speed, High HP, High Attack,Medium Cost)


#### Defenders - Towers
Ranged (Close, Medium and Far Ranges)
* 	Attack Types (One Target,Area Attack)
* 	Attack Speed (Low, Medium, High)
* 	If tower can be leveled up, level up all the basic stats
* 	Make 4 or so types of towers using Options Above, 
* 	For start we need only two 3d models fot tower, and modify the 3d models slightly when leveeling Up
* 	Towers use Autoaim system


#### Building
1. Edifici Històric, Universitat de Barcelona
2. Enemy building (Universitat Politècnica de Catalunya, for example)

### Map
Barcelona nowadays.

## 3d Models Project Roadmap

* Lampost (Farola)
* Rock(Piedra) Proyectil
* Water Source (Una fuente de agua)	
**Towers With 3 levels**
* Level 1 tower
* Level 2 tower
* Level 3 tower (El modelo de la torre que ya esta hecha sera esta, hacer los otros con menos pisos o mas pequenias)

	
### UB Main Building
**Level 1**
* Standart model DONE (El modelo de la ub de ahora sera este)
* Medium destroyed model
* Almost destroyed model

**Level 2**
* Standart model
* Medium destroyed model
* Almost destroyed model

**Level 3**
* Standart model
* Medium destroyed model
* Almost destroyed model
			
### UPC BUILDING
* Standart model

### 4 Random Buildings to put in map (Like the ones found in barcelona)
*  BUILDING1
*  BUILDING2
*  BUILDING3
*  BUILDING4

***

### How to play
- There are two teams.
- The player can decide what team he wants to play with.
- The aim of the player is to protect himself from the attack of the enemy. This means keeping alive as long as possible.
- The aim of the enemy is to attack and destroy the player.
  - The enemy is programmed with some IA.
  - The enemy has to follow the paths in the map.
  - The paths may vary: since it is a city map, cars have to follow streets, whereas pedestrians follow sidewalks... and police may use any random path.
- Once an enemy gets into the building, it hits it. The side of the building, then, gets damaged. Every time this happens, the building loses "credit". When the credit is over, the player has lost.
- The player protects himself by placing little towers throughout the building from which he can shoot the enemies.
  - These towers can be created when the player has enough credit.
  - These towers can shoot those enemies that are nearby when the player clicks on them.
  - These towers can be destroyed by the enemies.
  - These towers are placed with the mouse.
- The player also protects himself by shooting from the main tower.
- The player gets coins from shooting and killing the enemy.
- These coins can be used to repair any little tower or the main one, and also to place new ones.
- Coins are also earned by surviving a "screen" by an amount of time (one minute or so).
- Every time a screen finishes, if the player is still alive he has some time to use the coins to do reparations and to place little towers.
- While playing in a given screen, the player can also use the coins to do reparations and to place little towers, but the enemies are attacking in the meanwhile.