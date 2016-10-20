# Què volem per l'Sprint 1?

- Un menú per poder elegir característiques de la partida.
- Començar a jugar.
- Un terreny amb textura bàsica (pot ser pla).
- Modelatge amb estètica bàsica de la torre.
- Que la torre llenci algun tipus de projectil.
- Modelatge amb estètica bàsica d'almenys un enemic.
- Que els enemics llencin algun tipus de projectil.
- Música i efectes sonors: Posar música de fons als títols principals i fer l'efecte de so al llançar algun projectil.
- Llum i ambientació: Col·locar una llum que faci un ambient UB (a definir què vol dir això).
- Càmera: Es vol veure una càmera isomètrica que enfoqui la torre contínuament.

# Com ho volem fer?

A classe vam recórrer el [Product backlog](Product backlog). Posteriorment, a les [Design notes](Design notes) hem perfilat l'abast del joc d'una forma més precisa.

A l'hora d'afrontar aquest sprint hauríeu de fer el següent:

- A cada equip, agafeu el backlog amb les èpiques que vam identificar com pròpies del vostre equip.
- Creeu tasques/issues que les referenciïn d'acord al comentat a classe.

Per exemple, donat _#1 As a player I want to place units in order to beat the enemy units. TEAMS A, B, C_, 
- el team A (models i buildings) pot crear una història del tipus _#1.1 As a player I want to have units._, per la qual crearíeu diferents tasques del tipus _1/ Crear torreta que llenci pedres_ i _2/ Visualitzar ombra de la torreta al terra_ o similar.
- En paral·lel, l'equip B (lògica) podria crear _1/ Implementar acció de llençar pedres_, _2/ Implementar acció d'indicar quant crèdit de pedres li queda a la torreta_.

Valoreu quantes hores pot significar una tasca determinada i poseu tantes tasques fins que sumin 8 h totals per persona i sprint.

Pot ajudar-vos editar la pàgina de _Product backlog_ creant una subsecció per cada equip on anar desglossant les èpiques en històries.

# TEAM A
Scrum master: Domenech Miro Judit 
[Sprint 1 Project Team A](https://github.com/NestorTejero/ES2016B/projects/4)

**Story #1 As a player I want to place units in order to beat the enemy units**
* [#23](https://github.com/NestorTejero/ES2016B/issues/23) Crear torres @jesusleon1995

**Story #2 As a Graphic designer I want a design for my characters based on the University of Barcelona in 2016.**
* [#21](https://github.com/NestorTejero/ES2016B/issues/21) Crear Edifici UB @pauortega
* [#20](https://github.com/NestorTejero/ES2016B/issues/20) Crear personaje janitor @stefanlonn
* [#19](https://github.com/NestorTejero/ES2016B/issues/19) Crear personaje manifestant @jdomenmi7
* [#18](https://github.com/NestorTejero/ES2016B/issues/18) Crear personaje freshman @jdomenmi7
* [#25](https://github.com/NestorTejero/ES2016B/issues/25) Crear personaje professor @vfernaco
* [#17](https://github.com/NestorTejero/ES2016B/issues/17) Crear personaje angry Student @stefanlonn
* [#24](https://github.com/NestorTejero/ES2016B/issues/24) Crear personaje Exchange Student @jesusleon1995
* [#22](https://github.com/NestorTejero/ES2016B/issues/22) Crear Campus Nord @vfernaco
* [#29](https://github.com/NestorTejero/ES2016B/issues/29) Crear Barril de cervesa (arma) @jesusleon1995
* [#28](https://github.com/NestorTejero/ES2016B/issues/28) Crear calculadora (arma) @pauortega
* [#27](https://github.com/NestorTejero/ES2016B/issues/27) Crear iPhone (arma) @pauortega

**Other Issues**
* [#67](https://github.com/NestorTejero/ES2016B/issues/67) Organize models into folders @jesusleon1995


# TEAM B
Scrum master: Ubeda Martinez Iñaki

**Story #1 As a player I want to place units in order to beat the enemy units.**
* [#39](https://github.com/NestorTejero/ES2016B/issues/39) Unit Spawn Logic - @niko277
* [#48](https://github.com/NestorTejero/ES2016B/issues/48) Navigation System - @kkaren
* [#86](https://github.com/NestorTejero/ES2016B/issues/86) Unitshoot - @sashadgt

**Story #3 As a player I want a tower to defense**
* [#36](https://github.com/NestorTejero/ES2016B/issues/36) Weapon Logic - @kkaren
* [#40](https://github.com/NestorTejero/ES2016B/issues/40) Dummy Objects and dummy terrain - @iubeda
* [#40](https://github.com/NestorTejero/ES2016B/issues/40) Dummy for scripting - @solero93

**Story #5 As a Game Designer I want to have different resources to create new unities.**
* [#34](https://github.com/NestorTejero/ES2016B/issues/34) Click Logic - @sashadgt
* [#54](https://github.com/NestorTejero/ES2016B/issues/54) Upgrade / Repair Logic - @solero93

**General issues **
* [#31](https://github.com/NestorTejero/ES2016B/issues/31) Class diagram - @solero93
* [#32](https://github.com/NestorTejero/ES2016B/issues/32) Create base classes - @solero93
* [#33](https://github.com/NestorTejero/ES2016B/issues/33) Create terrain - @iubeda
* [#38](https://github.com/NestorTejero/ES2016B/issues/38) Win-Lose - @joanbenito
* [#59](https://github.com/NestorTejero/ES2016B/issues/59) General Game design - @sashadgt
* [#95](https://github.com/NestorTejero/ES2016B/issues/95) Move stuff to TestScene - @kkaren

# TEAM C
Scrum master: Campos Martin Victor

**Story #1 As a player I want to be able to select different difficulties and options.**
* [#5](https://github.com/NestorTejero/ES2016B/issues/5) Initial Menu - @ire925
* [#6](https://github.com/NestorTejero/ES2016B/issues/6) Creation Scene Difficulty - @ire925

**Story #2 As a player I want to have an eagle vision.**
* [#10](https://github.com/NestorTejero/ES2016B/issues/10) Simple cam - @quimix93

**Story #3 As a player I want to hear the sound effects and music.**
* [#13](https://github.com/NestorTejero/ES2016B/issues/13) Intro and Main Music - @vcampoma7
* [#12](https://github.com/NestorTejero/ES2016B/issues/12) Sound FX - @vcampoma7

**Story #4 As a designer I want to have a nice looking HUD.**
* [#9](https://github.com/NestorTejero/ES2016B/issues/9) Connect HUD to the Game - @ifernapa10
* [#8](https://github.com/NestorTejero/ES2016B/issues/8) HUD Structure - @majosa

**General issues **
* [#11](https://github.com/NestorTejero/ES2016B/issues/11) Map Illumination - @quimix93
* [#7](https://github.com/NestorTejero/ES2016B/issues/7) Main Menu InGame - @JMeyerr

