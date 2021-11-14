# Summary
- **Number of players:**  
  Minimum 4 players (2 teams, with 1 leader for each team)  
- **Requirements:**  
  - A way how to chat to each other within the room.  
  - Access to any device that can open that application in browser (mobile or desktop)
- **Main goal:**  
  Guess the all cards that belongs to your team  

# Game creation
We can join or host a new game. Every not started game is visible on the main page as the button with unique **room id**. To join to that lobby just click on that button and you will be moved to that room. But if there are any rooms available you have to create your own one:

### Room creation
 
To host a new game click on the **"Create Game"** button in main menu. Then you will see the dialog with game settings. You can assign a specific room ID and the amount of game cards that will take part in the play. Then from the game card package list select this one that suits you. Each package has the number in the top right corner that indicates how many cards it contains. 

<div style="display:flex;">
<img src="https://raw.githubusercontent.com/radek2s/KarcioszkiGame/develop/docs/images/MainPage.jpg">
<img src="https://raw.githubusercontent.com/radek2s/KarcioszkiGame/develop/docs/images/GameCreation1.jpg">
<img src="https://raw.githubusercontent.com/radek2s/KarcioszkiGame/develop/docs/images/GameCreation2.jpg">
</div>

### Lobby

When the room is created users are able to join to this lobby. Inside user can decide which team he want to play. Each team needs a Leader who will have an overview to each card on the table. To start the game we need at least 4 players: one leader and at least one casual player for each team. To leave the lobby use this "cancel" button that is placed in top-left corner of the page. Instead your "ghost" will be still visible inside the lobby. When the last person will leave the lobby the room will be closed. When everyone is ready the game can be started. 

# Game rules
Main goal of that game is to guess all of the cards that match the colour of your team. (So for example red team must find all red cards.) To do that the leader has to say the **"keyword"** and select the amount of cards that match to that word. Then his teammates must select the valid cards with words that they think are their cards. The team which first guess the last card is the winner! But beware! There is also a black card among them. Any player that click on that card it brings disaster to his team and they immediately lose the game. 

### Leader point of view
When user is playing as a leader his task is to share his knowledge to his team about the cards that has the same colour as his team. To do that he has to use **just one word** that he says to his teammates. After that he must click using the buttons section in top right section on the screen to inform players how many card match to his "keyword". He must be aware of all cards that are on the map because sometimes that "keyword" may match also to the words from opposite team. That is important because when the card is revealed it will immediately take action. So if user click on the valid card he can still try to guess other cards if team has remaining moves. But every time when player click on the wrong card his team loose the turn and has to wait for 
other team until they finish their moves. But if your teammates click on the black card your team will loose the whole game immediately. So try to use such keywords that are not associated with that black card.

<div style="display:flex;">
<img src="https://raw.githubusercontent.com/radek2s/KarcioszkiGame/develop/docs/images/GameCreation3.jpg">
<img src="https://raw.githubusercontent.com/radek2s/KarcioszkiGame/develop/docs/images/GameCreation4.jpg">
<img src="https://raw.githubusercontent.com/radek2s/KarcioszkiGame/develop/docs/images/GameCreation5.jpg">
</div>

### Player point of view
When you play as a normal player your goal is to guess as much cards that match the keyword said by you leader as you only can. The faster you guess all the cards the faster your team will win. But be careful because you can click on wrong cards and that will break your turn. You can recognise to which team you belongs by the colour of the top bar. Meanwhile when you are thinking the opposite team has the cards blocked. So you don't have to worry about them. If you want to stop the turn earlier you can click on the "End turn" button.

# Game Cards Package creation
To play the game we need a Game Cards Package that will contain at least 15 words that will became the game cards. There is no strict rules how this words should looks like but it would be nice to make something that is a common for them. The best fun is when the meaning of the words is very close because later users will have to think harder to connect this word together. 

![Package Creation](https://raw.githubusercontent.com/radek2s/KarcioszkiGame/develop/docs/images/PackageCreator.jpg)