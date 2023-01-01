# `:awaiting`
## type: `Keyword`  
`:awaiting` is used to tell you what the game wants your io-handler to respond with.  
I've also listed what `get-actions` will return.  
Possible values for `:awaiting` are:
- `:draw-or-knock`  
  - | Option Index | Action |
    |:---:|:---|
    |0|Draw from deck|
    |1|Draw from discard|
    |2|Knock (disabled if someone has already knocked)|
- `:discard`  
  - | Option Index | Action |
    |:---:|:---|
    |0|Discard first card|
    |1|Discard second card|
    |2|Discard third card|
    |3|Discard fourth card|
- `:start-turn`
  - | Option Index | Action |
    |:---:|:---|
    |0|Continue|
  - this is simply allows for you to display information about who is going next, when done `(perform-action 0)` will continue. Optionally, allow your users to input anything here, but always use `(perform-action 0)`.
- `:end-round`
  - | Option Index | Action |
    |:---:|:---|
    |0|Continue|
  - this is allows for you to display information about who won and lost the round, what the scores are, etc, when done `(perform-action 0)` will continue. Optionally, allow your users to input anything here, but always use `(perform-action 0)`.

# `:deck`
## type: `PersistentVector` of `PersistentArrayMap`
The deck of undrawn cards.  
Each card is a map with the following keys:
|key|vals|
|---|---|
|`:face`|any number from 2-10, `:A`, `:J`, `:Q`, or `:K`|
|`:suit`|`:hearts`, `:clubs`, `:diamonds` or `:spades`|
|`:name`| a `String` representation of the card, `9♥` for example|
|`:value`|point value of the card, `Long`|

# `:discard`
## type: `PersistentArrayMap`
The most recently discarded card. Not a collection, as only the most recently retrieved card can ever be picked up.

# `:knocking-player`
## type: `Long`
If a player knocks this will correspond to their index, otherwise nil.

# `:players`
## type: `PersistentVector` of `PersistentArrayMap`
Your players