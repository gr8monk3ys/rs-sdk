---
name: sdk-quick-reference
description: One-line tables of the most used bot.* actions (walkTo, chopTree, openBank, buyFromShop, ...) and sdk.* queries and send* calls (getState, findNearbyNpc, clickDialogByText, waitForCondition, ...). Use when writing or fixing a bot script and you need the method name for an action.
---

### bot.\* Quick Reference

| Method                          | What it does                                                     |
| ------------------------------- | ---------------------------------------------------------------- |
| `walkTo(x, z, tolerance?)`      | Pathfind to coords, opens doors along the way                    |
| `talkTo(target)`                | Walk to NPC, start dialog                                        |
| `interactNpc(target, option?)`  | Walk to NPC, interact with any option (e.g. `'trade'`, `'fish'`) |
| `interactLoc(target, option?)`  | Walk to loc, interact with any option (e.g. `'mine'`, `'smelt'`) |
| `attack(target)`                | Walk to an NPC or player and start combat                    |
| `castSpell(target, spell)`      | Cast a combat spell on an NPC or player                         |
| `pickpocketNpc(target)`         | Pickpocket NPC, detects XP gain vs stun                          |
| `chopTree(target?)`             | Chop tree, wait for logs                                         |
| `pickupItem(target)`            | Pick up ground item                                              |
| `openDoor(target?)`             | Open a door or gate                                              |
| `openBank()`                    | Open nearest bank                                                |
| `depositItem(target, amount?)`  | Deposit item to bank                                             |
| `withdrawItem(slot, amount?)`   | Withdraw item from bank                                          |
| `closeInterface()`              | Close any open modal (shop, bank, book, quest scroll)            |
| `closeShop()` / `closeBank()`   | Close the shop / bank interface                                  |
| `openShop(target?)`             | Open shop via shopkeeper NPC                                     |
| `buyFromShop(target, amount?)`  | Buy item from open shop                                          |
| `sellToShop(target, amount?)`   | Sell item to open shop                                           |
| `equipItem(target)`             | Equip from inventory                                             |
| `unequipItem(target)`           | Unequip to inventory                                             |
| `eatFood(target)`               | Eat food, returns HP gained                                      |
| `useItemOnLoc(item, loc)`       | Use inventory item on loc (e.g. fish on range)                   |
| `useItemOnNpc(item, npc)`       | Use inventory item on NPC                                        |
| `burnLogs(target?)`             | Light logs with tinderbox                                        |
| `fletchLogs(product?)`          | Fletch logs with knife                                           |
| `craftLeather(product?)`        | Craft leather with needle                                        |
| `smithAtAnvil(product)`         | Smith bars at anvil                                              |
| `dismissBlockingUI()`           | Dismiss level-up dialogs (called automatically by all actions)   |
| `navigateDialog(choices)`       | Auto-click through dialog options                                |
| `skipTutorial()`                | Skip the tutorial island                                         |

### sdk.\* Commonly Used Directly

| Method                                              | What it does                                        |
| --------------------------------------------------- | --------------------------------------------------- |
| `getState()`                                        | Full world state snapshot                           |
| `getSkill(name)` / `getSkillXp(name)`               | Skill info                                          |
| `getInventory()` / `findInventoryItem(pattern)`     | Inventory queries                                   |
| `findNearbyNpc(pattern)` / `findNearbyLoc(pattern)` | Find nearby entities                                |
| `findNearbyPlayer(pattern)` / `getNearbyPlayers()`  | Find other players                                  |
| `findGroundItem(pattern)`                           | Find ground items                                   |
| `getDialog()`                                       | Current dialog state                                |
| `sendClickDialog(option)`                           | Click dialog option by its published `index`        |
| `clickDialogByText(pattern)`                        | Click dialog option by label — prefer this          |
| `sendClickComponent(id)`                            | Click interface button                              |
| `sendCloseModal()` / `sendCloseShop()`              | Close the open modal / shop                         |
| `sendDropItem(slot)`                                | Drop inventory item                                 |
| `sendUseItem(slot)`                                 | Use inventory item (bury, etc.)                     |
| `sendUseItemOnItem(src, dst)`                       | Combine two items                                   |
| `say(text)`                                         | Send chat, auto-chunked past the length cap         |
| `dm(name, text)`                                    | Send a private message, auto-chunked                |
| `getChat(opts?)` / `getNewChat(opts?)`              | Read chat history (500-deep) / only unseen messages |
| `waitForChat(opts?)`                                | Wait for a message (`{from, matching, timeout}`)    |
| `waitForCondition(pred)`                            | Wait for state predicate                            |
| `waitForTicks(n)`                                   | Wait n game ticks                                   |
| `scanNearbyLocs(radius?)`                           | Async extended-range loc scan; must be awaited      |

See `sdk/API.md` for exact async signatures, parameter defaults, and return
types.
