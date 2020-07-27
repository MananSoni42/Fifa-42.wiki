```python
class HumanTeam(Team)
```

A team of human players

<a name="human.HumanTeam.update"></a>
## update

```python
 | update(action, ball)
```

Select a player (based on the Ball's state) and update the team's state based on the received actions and the ball's position

<a name="human.HumanTeam.draw"></a>
## draw

```python
 | draw(win, debug)
```

Draw the human team

<a name="human.HumanTeam.select_player"></a>
## select\_player

```python
 | select_player(ball)
```

Select the player that is controlled by the keyboard

**Working**:

- If ball is near the D-area, keeper gets automatic control
- Otherwise the player nearest to the ball has control (ties are broken randomly)

<a name="human.HumanTeam.formation_dir"></a>
## formation\_dir

```python
 | formation_dir(id)
```

Send player (with the given ID) to his designated place in the formation

**Working**:

- If player is in-line (horizontally or vertically), move directly towards original point (U/L/D/R)
- Otherwise choose 2 directions that take you closer to the original point and choose one of them randomly (UL/UR/DL/DR)

<a name="human.HumanTeam.move"></a>
## move

```python
 | move(state_prev, state, reward)
```

Move a human team

**Working**:

- Player nearest to the ball moves through keyboard
- All other players return to their original positions (if maintain_formation is set)
