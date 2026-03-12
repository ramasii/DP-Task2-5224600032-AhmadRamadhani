# Step 1 — Write the Core Loop
1. Player draws cards
2. Player selects cards
3. Player plays hand or discard
4. System resolves player action
5. Player receives chips
6. Player draws cards
7. Round ends, player receives money
8. Shop opens
9. Player buys cards or passes
10. Repeat

# Step 2 — Identify the Invariants
1. Which steps in your loop must NEVER change order?
Draw cards, select cards, play hand or discard, resolve player action, receive chips, round ends, receive money, shop opens, buy cards or pass.
2. Which components must always exist for the game to function?
Player, cards, chips, money, shop.
3. What would break if the order changes?
- If the player does not draw cards before selecting, they would have no cards to select.
- If the player does not play their hand or discard before resolving their action, the system would not know what action to resolve.
- If the player does not receive money before the round ends, they would not have any money to use in the shop.

# Step 3 — Identify Mutable Elements
List at least 3 mutable elements in your game.
Explain briefly why these are mutable and not invariant.
1. The specific cards drawn by the player. This is mutable because it can change each time the player draws cards, and it does not affect the overall structure of the game loop.
2. The amount of chips received. This is mutable because it can vary based on the player's actions and the cards they play, but it does not change the order of the steps in the game loop.
3. The items available in the shop. This is mutable because it can change each round, providing variety and different strategic options for the player, but it does not affect the core loop of the game.

# Step 4 — Implement a C++ Core Loop Skeleton
Write a minimal C++ structure (like Task 1) that reflects your game loop. You do NOT need full
gameplay.
You only need:
1. A RunSession (or GameSession)
2. Clearly separated phases
3. Placeholder logic (print is allowed)
```cpp
void startGame(){
    startRonde();
    insertRandomCardsIntuHand();
    chooseCards();
    evaluateAndShowPokerHand();
    hitungMoneyBonus();
    openShop();
    startRonde(); 
}
```

# Reflection
1. What is the invariant structure of your game?
Coreloop: draw cards, select cards, play hand or discard, resolve player action, receive chips, round ends, receive money, shop opens, buy cards or pass.
2. What parts are mutable?
- The specific cards drawn by the player.
- The amount of chips received.
- The items available in the shop.
3. If you wanted to add a new feature, which class would change?
Joker, Shop.
4. If you changed the loop order, what would break?
Will break the flow of the game and may lead to situations where the player has no cards to select or play. 