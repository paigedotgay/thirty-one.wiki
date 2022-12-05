# Representing the Gamestate

gamestate  
```
├── `:awaiting`  
├── `:deck`  
├── `:discard`  
├── `:knocking-player`  
└── `:players`  
       ├── `:name`  
       ├── `:hand`  
       ├── `:hand-points`   
       └── `:lives`  
```

## awaiting
:awaiting is used to tell you what the game wants your input manager to respond with.  
for each :awaiting category there are a few things you can reply with.  

### draw-or-knock
*Note, these are not strings, they are Clojure keywords*
|Keyword|Description
|---|---|
|`:draw-from-deck`|The current player (index 0 :players) draws a card from the deck|
|`:draw-from-discard`|The current player (index 0 :players) draws a card from discard|
|`:knock`|The current player (index 0 :players) knocks (this is unavailable if someone has already knocked|

### discard
reply with the index of the card the active player (index 0 :players) wishes to discard.

### ready
reply with anything, this is simply ensuring you have time to display information

---

## deck
The deck of undrawn cards

---

## discard
The most recently discarded card. Not a collection, as only the most recently retrieved card can ever be picked up.

---

## knocking-player
If a player knocks they'll be here, otherwise nil.

---

## players
Your players
|sections|descriptions|
|---|---|
|:name| Player name|
|:hand| The cards the player is holding|
|:hand-points|The value of the players hand|
|:lives|Player is eliminated when lives hit 0|
