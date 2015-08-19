#Development Installation
##Prerequisites:
`Git`
`Meteor`
###Now just clone and start the app:

    git clone https://github.com/RocketChat/Rocket.Chat.git
    cd Rocket.Chat
    meteor

###Using docker:

    git clone https://github.com/RocketChat/Rocket.Chat.git
    cd Rocket.Chat
    docker run -it -p 3000:3000 -v "$(pwd)":/app danieldent/meteor

###Using node with compiled version
More prerequisites: **Node and MongoDB**
http://stackoverflow.com/questions/31737086/how-to-install-github-rocket-chat-files-on-server