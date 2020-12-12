# Reputation Events
Avalon Reputation comes with a set of cancellable and adjustable events. These events are typically related to the changing of a player's reputation info. All of these events include the player who's reputation is being changed, their old and new values, and more.

## List of Events

### PlayerGainReputationEvent
Called when a player's reputation increases. Includes `setAmount()` method for adjusting the final reputation increase.

### PlayerLoseReputationEvent
Called when a player's reputation decreases. Includes `setAmount()` method for adjusting the final reputation decrease.

### PlayerGainReputationLevelEvent
Called when a player's reputation level increases. Includes `setNewLevel()` method for adjusting the final reputation level, as well as a `setNewRep()` method for changing the final reputation value for the player.