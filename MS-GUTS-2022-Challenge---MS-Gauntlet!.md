# The Challenge

### Build an AI Bot to compete in MS Gauntlet, a retro-styled game inspired by the 1980s classic 


* Build your bot in any language that supports UDP socket communication.
* Control your bot via an API, and receive information about the world from the server. 
* Survive, find treasure and get to the exit!
 


# API

* Messages are simple string format - "messagetype:argument1,argument2,argument3..."
* Messages are sent via UDP. This is a connection-less protocol, that does not guarantee delivery or order. 

## Client to Server Messages - commands the client can send to the server

* requestjoin:name
* moveto:posX,posY
* fire:
* turnto:
* facedirection:
* stop:

## Server to Client Messages - information the server sends to clients

* playerjoined:name,posX,posY
* playerupdate:posX,posY,health,ammo,hasKey
* nearbywalls:posX,posY,posX,posY,posX,posY.....
* nearbyfloors:posX,posY,posX,posY,posX,posY....
* nearbyitem:itemType,posX,posY
* nearbyplayer:name,posX,posY
* exit:posX,posY



# Judging Criteria



# Tips

