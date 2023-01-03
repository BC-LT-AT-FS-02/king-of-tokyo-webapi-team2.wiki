![kot](https://cf.geekdo-images.com/m_RzXpHURC0_xLkvRSR_sw__opengraph/img/EtHvLJyDLe8vDUPKrp9DHbKTnRI=/fit-in/1200x630/filters:strip_icc()/pic3043734.jpg)
# KING OF TOKYO

1. [What is King of Tokyo?](#what-is-king-of-tokyo?)
2. [KoT Rulebook](#kot-rulebook)
3. [What do we accomplish?](#what-do-we-accomplish?)
3. [API Endpoints](#api-endpoints)

## What is King of Tokyo?
King of Tokyo is a 2-6 multiplayer gameboard where you play as mutant monsters, gigantic robots, or strange aliens—all of whom are destroying Tokyo and whacking each other to become the one and only King of Tokyo. 
 
At the start of each turn, you roll six dice, which show the following six symbols: 1, 2, or 3 Victory Points, Energy, Heal, and Attack. Over three successive throws, choose whether to keep or discard each die in order to win victory points, gain energy, restore health, or attack other players. 
 
The fiercest player will occupy Tokyo, and earn extra victory points, but that player can't heal and must face all the other monsters alone! As a player you will also count with special cards purchased with energy that have a permanent or temporary effect, such as the growing of a second head which grants you an additional die, body armor, nova death ray, and more.... 
 
In order to win the game, one must either destroy Tokyo by accumulating 20 victory points, or be the only surviving monster once the fighting has ended. 

## KoT Rulebook
https://cdn.shopify.com/s/files/1/0049/3351/7425/files/KOT2-rulebook_EN.pdf?1387

## What do we accomplish?
The KOT project is a REST API service that contains among other things, models, services, and controllers that allows to setup and configure a King of Tokyo board game based on the pre existing rules. The REST API contains 'Monster', 'Player', 'Game', and more, where it's possible to retrieve, post, update, or delete data from the cloud hosted database through the endpoints we put in place.

## API Endpoints
- [_Player_](http://ec2-34-200-230-34.compute-1.amazonaws.com:7021/player)
- [_Monster_](http://ec2-34-200-230-34.compute-1.amazonaws.com:7021/monster)
- [_Game_](http://ec2-34-200-230-34.compute-1.amazonaws.com:7021/game)
- [_Turn_](http://ec2-34-200-230-34.compute-1.amazonaws.com:7021/turn)

