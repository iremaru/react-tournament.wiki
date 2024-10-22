# Tournament wiki

Welcome to the react-tournament wiki!

## 💼Business logic

### 🏆Tournament flow

1. The user can select the participants.
2. If the total number of participants is a power of two, it will be possible to move on to the next phase: Setting up the tournament rounds.
3. Once the rounds are set, the participants will be distributed among the battles of that round.
4. The user can start the first battle of this round by clicking the play button.
5. When the battle ends, if autoplay is checked, the next battle will automatically start. If it's not checked, the user must press play to start the next battle.
6. When the last battle of the current round has ended, the next round will be set up, and the current winners will be distributed among the new battles to be played. The user can start the round in the same way they start a battle.
7. When the final round has ended, a podium with the tournament winners will be displayed.
8. If the user presses the restart button, a new tournament will be set up.

![tournament flow](./images/TournamentFlow_v241022.webp)

### 👑Other rules

- The user can cancel the current tournament at any time.
