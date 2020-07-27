```python
class OriginalAITeam(Team)
```

The AI team used in the original (C++) version

<a name="original_ai.OriginalAITeam.select_player"></a>
## select\_player

```python
 | select_player(ball)
```

Select the player that is controlled by the keyboard
    - If ball is near the D-area, keeper gets automatic control
    - Otherwise the player nearest to the ball has control (ties are broken randomly)

<a name="original_ai.OriginalAITeam.formation_dir"></a>
## formation\_dir

```python
 | formation_dir(id)
```

Send player with given id to his designated place in the formation

<a name="original_ai.OriginalAITeam.move"></a>
## move

```python
 | move(state_prev, state, reward)
```

Move each player
