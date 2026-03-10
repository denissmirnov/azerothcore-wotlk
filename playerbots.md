# Playerbots Architecture Guide

## Overview

**Playerbots** is a module for AzerothCore that adds AI-controlled player bots. The core idea is that bots behave like real players: grinding, completing quests, participating in raids and battlegrounds.

### Key Components

```
┌─────────────────────────────────────────────────────────────────┐
│                     PlayerbotAI (core)                          │
│  - State: BOT_STATE_COMBAT / NON_COMBAT / DEAD                  │
│  - UpdateAI() - main update loop                                │
│  - Packet handling (client simulation)                          │
└─────────────────────────────────────────────────────────────────┘
                                    │
        ┌───────────────────────────┼───────────────────────────┐
        │                           │                           │
        ▼                           ▼                           ▼
┌──────────────┐        ┌──────────────────┐          ┌─────────────────────┐
│   Engine     │        │     Strategy     │          │      Action       │
│ (execution)  │◄───────┤ (behavior)       │◄─────────┤ (actions)         │
│ - Queue      │        │ - CombatStrategy │          │ - CastSpell       │
│ - Triggers   │        │ - Grinding       │          │ - MoveTo          │
│ - Multipliers│        │ - FollowMaster   │          │ - Loot            │
└──────────────┘        └──────────────────┘          └─────────────────────┘
```

## Entry Points

**Main entry point:** `modules/mod-playerbots/src/Script/playerbots_loader.cpp`

- `Addmod_playerbotsScripts()` - Module initialization that registers all playerbot scripts with AzerothCore
- Loaded by AzerothCore's module system during world server startup

**Key classes:**
- `PlayerbotAI` - Core AI controller for individual bots
- `Engine` - Action execution framework
- `Strategy` - Behavioral patterns
- `Action` - Individual bot actions
- `Trigger` - Event detection mechanisms

## Bot Lifecycle

### 1. Creation Phases

**Account Setup:**
- Random bot accounts created (500-2000 by default)
- Characters created with randomized names, classes, and gear

**Character Login:**
- Bots log into world via `RandomPlayerbotMgr`
- Bots can also be added manually via `.playerbot bot add` command
- Alt bots are created on player accounts and can be logged in as alts

**Initialization:**
- Level assignment based on configuration
- Gear distribution with item scoring
- Talent specialization setup
- Strategy configuration based on class/role

### 2. Active Phase

**Update Loop:**
- Continuous AI processing (~100ms intervals)
- Different engines activate based on bot state (combat/non-combat/dead)
- Command handling via chat messages
- World interaction through packet simulation

**Command Handling:**
- Bots respond to player commands via chat
- Packet handlers intercept game events
- Triggers detect conditions for action selection

### 3. Termination

- Logout when commanded or server shuts down
- AI objects destroyed
- State optionally persisted to database

## AI System Architecture

### Decision-Making Flow

1. **Update Cycle**: `PlayerbotAI::UpdateAI()` called periodically (~100ms)
2. **State Handling**: Different engines activate based on bot state:
   - `BOT_STATE_COMBAT` - Active combat
   - `BOT_STATE_NON_COMBAT` - Idle, questing, grinding
   - `BOT_STATE_DEAD` - Spirit healer / resurrection
3. **Trigger Processing**: Event detectors check for conditions:
   - `HealthTriggers` - Health state changes
   - `CombatTriggers` - Combat-related events
   - `LootTriggers` - Loot availability
   - `WorldPacketTrigger` - Network packet events
4. **Action Selection**: Strategies generate potential actions with relevance scores
5. **Execution**: Highest priority action executed through Engine

### Engine Components

Each bot has three engines (one per state):

```
Engine structure:
- Queue-based action scheduling
- Trigger processing
- Strategy management and relevance scoring
- Multiplier system for action prioritization
```

**Engine methods:**
- `DoNextAction()` - Execute next queued action
- `ProcessTriggers()` - Check and process triggers
- `CalculateRelevance()` - Score actions based on context
- `ExecuteAction()` - Run selected action

### Strategy System

**Strategy types:**

| Category | Examples |
|----------|----------|
| Combat | CombatStrategy, MeleeCombatStrategy, RangedCombatStrategy |
| Role | TankAssistStrategy, DpsAssistStrategy, GuardStrategy |
| Activity | GrindingStrategy, QuestStrategies, TravelStrategy |
| Social | FollowMasterStrategy, GuildStrategy, GroupStrategy |
| Specialized | BattlegroundStrategy, DuelStrategy, FishingStrategy |

**Strategy hierarchy:**
```
Strategy (base)
├── CombatStrategy
├── NonCombatStrategy
├── GrindingStrategy
├── FollowMasterStrategy
├── LootNonCombatStrategy
└── ... (50+ strategies)
```

### Action System

**Common actions:**
- `CastSpellAction` - Spell casting
- `AttackAction` - Attack target
- `MoveToAction` - Navigation
- `LootAction` - Collect loot
- `QuestAction` - Accept/complete quests
- `InventoryAction` - Item usage

**Action context:**
- `ActionContext` - General action data
- `ChatActionContext` - Chat-related actions
- `WorldPacketActionContext` - Packet handling actions

### Value System

**Values** provide decision context for strategies:

| Value | Purpose |
|-------|---------|
| `CurrentTargetValue` | Current target selection |
| `DpsTargetValue` | DPS target identification |
| `ThreatValues` | Threat assessment |
| `PartyMemberToHeal` | Healing priorities |
| `GrindTargetValue` | Monster selection for grinding |
| `LootValues` | Loot evaluation |

## Bot Types

| Type | Description |
|------|-------------|
| **RandomBot** | Auto-generated bots (500-2000), populate world, grind/quest |
| **AltBot** | Characters on player accounts, logged in as alts |
| **AddClass** | Quick creation of any class for party formation |

### Configuration

**Main config:** `modules/mod-playerbots/conf/playerbots.conf`

```
# Enable module
AiPlayerbot.Enabled = 1

# Random bot population
AiPlayerbot.MinRandomBots = 500
AiPlayerbot.MaxRandomBots = 500
AiPlayerbot.RandomBotAccountCount = 0  # Auto-determined

# Bot management
AiPlayerbot.MaxAddedBots = 40          # Max bots per player
AiPlayerbot.GroupInvitationPermission = 1

# Bot behavior
AiPlayerbot.BotAutologin = 0           # Auto-login alt bots
AiPlayerbot.SummonWhenGroup = 1        # Auto-summon when invited
AiPlayerbot.KeepAltsInGroup = 0        # Keep bots when master leaves

# Self-bot (player controls bot)
AiPlayerbot.SelfBotLevel = 1           # 0=disabled, 1=GM only, 2=all, 3=auto
```

## Database Schema

Uses separate `acore_playerbots` database:

| Table | Purpose |
|-------|---------|
| `playerbots_random_bots` | Random bot definitions and configuration |
| `playerbots_db_store` | Bot configuration storage |
| `playerbots_travelnode` | Navigation waypoints |
| `playerbots_equip_cache` | Gear templates |
| `playerbots_account_links` | Account linking for shared bots |
| `playerbots_speech` | Chat responses |
| `ai_playerbot_texts` | AI dialogue system |

## Packet Handling System

Bots use packet interception and simulation:

**Incoming handlers (from master):**
- `CMSG_GAMEOBJ_USE` - Using game objects
- `CMSG_AREATRIGGER` - Zone triggers
- `CMSG_QUESTGIVER_HELLO` - NPC interactions
- `CMSG_CAST_SPELL` - Spell casting observation

**Outgoing handlers (from bots):**
- `SMSG_GROUP_INVITE` - Group invitations
- `SMSG_GUILD_INVITE` - Guild invitations
- `SMSG_TRADE_STATUS` - Trade interactions
- `SMSG_LOOT_RESPONSE` - Loot distribution

## Commands

```
.playerbot bot add <name>              - Add bot to player's pool
.playerbot bot remove <guid>           - Remove bot from pool
.playerbot bot list                    - List player's bots
.playerbot bot ai <strategy>           - Change bot strategy
.playerbot bot init <level> <gear>     - Initialize bot level/gear
.playerbot bot equip <slot> <item>     - Equip item to bot

.playerbot rndbot add <class>          - Create randombot of class
.playerbot rndbot remove <guid>        - Remove randombot
.playerbot rndbot list                 - List randombots

.playerbot account link <account> <key> - Link accounts for shared control
.playerbot account unlink <account>     - Unlink account
.playerbot account setKey <key>         - Set security key
```

## Performance Considerations

- Supports thousands of bots simultaneously
- `AiObjectContext` caches values to reduce recalculations
- Event-driven architecture avoids unnecessary polling
- Threading: World thread processor (`WorldThr/`) handles async operations
- Performance monitoring: `.playerbots pmon` command

## Extending Playerbots

### Adding New Strategy

1. Create `NewStrategy.h/cpp` in `src/Ai/Base/Strategy/`
2. Inherit from `Strategy` base class
3. Implement `ReadValueNames()` and `GetActionNames()`
4. Register in `AiFactory`

### Adding New Action

1. Create `NewAction.h/cpp` in `src/Ai/Base/Actions/`
2. Inherit from `Action` base class
3. Implement `Execute()` method
4. Register in strategy's `GetActionNames()`

## Key Files

| File | Purpose |
|------|---------|
| `src/Bot/PlayerbotAI.h/cpp` | Core AI controller |
| `src/Bot/PlayerbotMgr.h/cpp` | Player bot manager |
| `src/Bot/RandomPlayerbotMgr.h/cpp` | Random bot manager |
| `src/Ai/Base/Strategy/` | Strategy implementations |
| `src/Ai/Base/Actions/` | Action implementations |
| `src/Script/PlayerbotCommandScript.cpp` | Chat commands |
| `src/Script/playerbots_loader.cpp` | Module initialization |