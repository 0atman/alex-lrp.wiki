# Character

```yaml
Character:
 - Name (string)
 - Player (string)
 - Reputation (integer)
 - Money (integer)
 - Notes (string)
```

For example,

```yaml
Character:
  name: "Drassilis 'Disaster' Deagen"
  player: "Tris"
  reputation: -100
  money: 1
  notes: "GMs should note that both the character and the player are constantly cheating"
```

#Mission

```yaml
Mission:
 - Name (string)
 - Players (list of players)
 - Reputation Reward (integer)
 - Money Reward (integer)
 - Notes (string)
```