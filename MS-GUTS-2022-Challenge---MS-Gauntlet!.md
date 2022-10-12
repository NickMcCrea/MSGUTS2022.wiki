# The Challenge

### Build an AI Bot to compete in MS Gauntlet, a retro-styled game inspired by the 1980s classic 


* Build your bot in any language that supports UDP socket communication.
* Control your bot via an API, and receive information about the world from the server. 
* Survive, find treasure and get to the exit!
 


# API


## Client to server

* requestjoin:name
* moveto:posX,posY
* fire:
* turnto:
* facedirection:
* stop:

## Server to client

* playerjoined:name,posX,posY
* playerupdate:posX,posY,health,ammo,hasKey
* nearbywalls:posX,posY,posX,posY,posX,posY.....
* nearbyfloors:posX,posY,posX,posY,posX,posY....
* nearbyitem:itemType,posX,posY
* nearbyplayer:name,posX,posY
* exit:posX,posY



# Judging Criteria



# Tips

