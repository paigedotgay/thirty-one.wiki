# Representing the Gamestate
these are the gamestate keys

## `:awaiting`
### type: `Keyword`  
`:awaiting` is used to tell you what the game wants your input handler to respond with.  
possible values are:
- `:draw-or-knock`  
  - use `gs/draw-from-deck`, `gs/draw-from-discard`, or `gs/knock`  
- `:discard`  
  - use `gs/discard`
- `:start-turn`
  - this is simply allows for you to display information about who is going next, when done you can set `:awaiting` to `:draw-or-knock` for the next player
- `:next-round`
  - this is allows for you to display information about who won and lost the round, what the scores are, etc.

## `:deck`
### type: `PersistentVector` of `PersistentArrayMap`
The deck of undrawn cards.  
Each card is a map with the following keys:
|key|vals|
|---|---|
|`:face`|any number from 2-10, `:A`, `:J`, `:Q`, or `:K`|
|`:suit`|`:hearts`, `:clubs`, `:diamonds` or `:spades`|
|`:name`| a `String` representation of the card, `9♥` for example|
|`:value`|point value of the card, `Long`|

## `:discard`
### type: `PersistentArrayMap`
The most recently discarded card. Not a collection, as only the most recently retrieved card can ever be picked up.

## `:knocking-player`
### type: `PersistentArrayMap`
If a player knocks they'll be here, otherwise nil.

## `:players`
### type: `PersistentVector` of `PersistentArrayMap`
Your players