# The Challenge

### Build an AI Bot to compete in MS Gauntlet, a retro-styled game inspired by the 1980s classic 

[[https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.co-optimus.com%2Freview%2F1412%2Fpage%2F1%2Fgauntlet-co-op-review.html&psig=AOvVaw0fbS5A98RLXnuvw6U96ZcA&ust=1665652925990000&source=images&cd=vfe&ved=0CAwQjRxqFwoTCOjM0eeu2voCFQAAAAAdAAAAABAI]]


* Build your bot in any language that supports UDP socket communication.
* Control your bot via an API, and receive information about the world from the server. 
* Survive, find treasure and get to the exit!
 
[[https://github.com/NickMcCrea/MSGUTS2022/blob/ac752cbfe681474d859cbe9cd1a2655b5e046141/WikiImages/StartScreen.PNG]]

# What You Need to Do

1. Write a bot in a language that supports UDP (i.e. almost any). 
2. Use the network API to spawn a character on the server. 
3. Use the information the server provides about the environment to navigate your way around.
4. Survive, battle your enemies, collect treasure.
5. Find your respective key, then head to the exit! 


# The Dungeon

The dungeon is randomly generated, and contains a number of items:
1. Food. Increases health if picked up.
2. Ammo. 
3. Colour coded keys, one per player.
4. Treasure.
5. An exit!

[[https://github.com/NickMcCrea/MSGUTS2022/blob/ac752cbfe681474d859cbe9cd1a2655b5e046141/WikiImages/dungeon.PNG]]


# Understanding the World

* Dungeons are composed of floor tiles and wall tiles. 
* The server informs clients of nearby dungeon tiles, in a radius around the player.
* The server informs clients of nearby items (keys, food, ammo, players, exit). 
* Dungeon tiles are 8x8 in size. 
* The X,Y coordinates are the center of the tile. 

[[https://github.com/NickMcCrea/MSGUTS2022/blob/355ae4380cb4017b44cd84893f19f750e95f4e7b/WikiImages/warrior.PNG]]

# API

* Messages are simple string format - "messagetype:argument1,argument2,argument3..."
* Messages are sent via UDP. This is a connection-less protocol, that does not guarantee delivery or order. 

## Client to Server Messages - commands the client can send to the server



* requestjoin:name  (name should be a short string display name unique to your bot). 
* moveto:posX,posY
* fire:
* facedirection:direction (where direction can be n,s,e,w,ne,nw,se,sw)
* movedirection:direction (where direction can be n,s,e,w,ne,nw,se,sw)
* stop:


## Server to Client Messages - information the server sends to clients

* playerjoined:name,posX,posY
* playerupdate:posX,posY,health,ammo,hasKey
* nearbywalls:posX,posY,posX,posY,posX,posY.....  (posX,posY pairs will repeat for every nearby wall segment)
* nearbyfloors:posX,posY,posX,posY,posX,posY....  (posX,posY pairs will repeat for every nearby floor segment)
* nearbyitem:itemType,posX,posY
* nearbyplayer:name,posX,posY
* exit:posX,posY



# Judging Criteria



# Tips

