Gifts are items which will give the player a random weapon or other item when clicked. Additionally there are configurable options, which allow giving players gifts randomly when spawning.<br>
And players can give gifts to other, allied players, by holding the gift item in hand and clicking the other player.

Gifts currently don't support giving multiple items (a whole kit) to the player, yet.

There is a module config which looks like this by default:
```yaml
# Determines if players can get at maximum one gift when spawning,
# instead of each gift having an independent chance to be given
# to the player.
max-one-gift-on-spawn: true
```

All gift settings with their default values:
```yaml
# General weapon settings, and their values for the default gift:

item:
  type: CHEST
  display-name: '&eAGift'
  lore: []

messages:
  on-use: ''
  # The death message format is not used for gifts.
  death-message-format: ''

# Limits are not used.
limits:
  match: 0
  player: 0

# Gift specific settings:

# The probability in percent that a player gets this gift item when
# spawning.
# In case there are multiple gifts and 'max-one-gift-on-spawn' is
# active, one gift will be selected first, depending on the
# individual probabilities, before this probability of the selected
# gift is evaluated.
# Default value is 0.0. The value shown here is the one of the
# default gift.
probability-on-spawn: 5.0

# A list of possible items the player can get when unwrapping the
# gift. Those either specifiy the item data, or some other weapon.
# Besides the item, each entry also specifies the item amount and
# the probability for the individual entry to be chosen, when the
# gift is unwrapped. And they contain an optional message, which
# is printed to the player, who is unwrapping the gift.
# The list is empty by default. The list shown here is the one of
# the default gift.
gifts:
  '1':
    # The item data.
    item:
      type: SNOW_BALL
      display-name: '&bPaintball'
    # The item amount.
    amount: 50
    # The probability, that this item is given to the player, who
    # is unwrapping the gift.
    probability: 20.0
    # The message which is printed, if the player receives this item.
    message: '&aGood luck with these balls!'
  '2':
    # The identifier of some weapon.
    weapon: flashbang
    amount: 2
    probability: 10.0
    message: '&aBlind them with these flashbangs!'
  '3':
    weapon: concussion
    amount: 2
    probability: 10.0
    message: '&aConfuse them with these concussions!'
  '4':
    weapon: grenade
    amount: 2
    probability: 5.0
    message: '&aMay these grenades be with you!'
  '5':
    weapon: grenade_mark_2
    amount: 2
    probability: 5.0
    message: '&aSome explosives for you!'
  '6':
    weapon: proximity_mine
    amount: 2
    probability: 10.0
    message: '&aI knew you ever wanted to be a sneaky killer!'
  '7':
    weapon: rocket_launcher
    amount: 2
    probability: 10.0
    message: '&aGive them hell with these rocket launchers!'
  '8':
    weapon: airstrike
    amount: 1
    probability: 5.0
    message: '&aAn airstrike is awaiting your order!'
  '9':
    weapon: orbitalstrike
    amount: 1
    probability: 5.0
    message: '&aOrbital support is awaiting your order!'
  '10':
    weapon: pumpgun
    amount: 1
    probability: 5.0
    message: '&aTake this weapon!'
  '11':
    weapon: gift
    amount: 2
    probability: 5.0
    message: '&aI got some more gifts for you!'
  '12':
    weapon: snowman_turret
    amount: 1
    probability: 3.0
    message: '&aThis comerade will fight for you!'
  '13':
    weapon: shotgun
    amount: 1
    probability: 3.0
    message: '&aThis weapon comes fresh from production!'
  '14':
    weapon: sniper
    amount: 1
    probability: 2.0
    message: '&aNo one can hide from your view!'
  '15':
    amount: 1
    probability: 2.0
    message: '&aYou had no luck this time :('
```