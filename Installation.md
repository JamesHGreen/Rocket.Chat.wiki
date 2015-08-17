#Development Installation
##Prerequisites:
`Git`
`Meteor`
###Now just clone and start the app:

    git clone https://github.com/RocketChat/Rocket.Chat.git
    cd Rocket.Chat
    meteor

###or use docker:

    git clone https://github.com/RocketChat/Rocket.Chat.git
    cd Rocket.Chat
    docker run -it -p 3000:3000 -v "$(pwd)":/app danieldent/meteor