# AGENTS.md

This file provides guidance for AI coding agents working with code in this repository.

## Quick Start

**AzerothCore** is a World of Warcraft server emulator (patch 3.3.5a) written in C++.
This branch includes the `mod-playerbots` module for AI-controlled player bots.

### Build & Test Commands

```bash
# Interactive build dashboard (recommended)
./acore.sh compiler build

# Or manual CMake build
mkdir -p var/build && cd var/build
cmake -DCMAKE_BUILD_TYPE=RelWithDebInfo -DBUILD_TESTING=ON ..
cmake --build . -j$(nproc)

# Run tests
./acore.sh test                    # Interactive test menu
./acore.sh test bash --all         # Run bash tests (BATS framework)
./acore.sh test core               # Run C++ unit tests (Google Test)

# Build only a single test binary
cmake .. -DBUILD_TESTING=ON
make unit_tests

# Run specific test with googletest filters
var/build/src/test/unit_tests --gtest_filter="FormulasTest.GetGrayLevel"

# Or directly:
src/test/unit_tests --gtest_filter="FormulasTest.*"
```

### Key Directories

| Path | Purpose |
|------|---------|
| `src/server/` | Core game server logic |
| `src/common/` | Shared utilities (macros, types, defines) |
| `src/test/` | C++ unit tests (Google Test) |
| `modules/mod-playerbots/` | Playerbot AI module |
| `apps/` | Build tools, test framework, startup scripts |
| `conf/dist/` | Configuration templates |
| `src/cmake/macros/` | CMake macros and build system |

## Code Style Guidelines

### File Organization

**Include guard format:**
```cpp
#ifndef ACORE_<FILENAME>_H
#define ACORE_<FILENAME>_H
// ... content ...
#endif // ACORE_<FILENAME>_H
```

**Module includes follow this pattern:**
- Shared headers in `src/server/shared/` and `src/common/`
- Game logic in `src/server/game/Entities/`, `src/server/game/Battlegrounds/`, etc.
- All source files include `<filename>.h` first, then system/library headers alphabetically

### Naming Conventions

| Category | Convention | Examples |
|----------|-----------|----------|
| Classes | PascalCase | `Player`, `Unit`, `CreatureAI` |
| Functions | camelCase | `GetHealth()`, `SendPacket()` |
| Member variables | `m_variableName` | `m_health`, `m_level` |
| Global/Static | `s_variableName` | `sWorld`, `sConfigMgr` |
| Constants | `kConstantName` or `MAX_XXX` | `kMaxPlayers`, `MAX_RACES` |
| Enums/PEDs | PascalCase | `Gender`, `Races`, `Class` |
| Namespaces | camelCase | `Acore::Logging`, `Acore::Math` |

### Types & Definitions

- Use fixed-width integer types: `uint8`, `uint16`, `uint32`, `uint64`, `int8`, etc.
- Defined in `src/common/Define.h`
- Use `std::string` for text (not `char*`)
- Prefer smart pointers: `std::shared_ptr`, `std::unique_ptr`
- Use `const` and `constexpr` where appropriate
- Use `static constexpr` for compile-time constants

### Formatting

- **Indentation:** 4 spaces (no tabs)
- **Line length:** ~120 characters max
- **Brace style:** Allman/BSD style (opening brace on new line for functions, K&R for control statements)
- **Includes:** Sorted by category (system, then project, then local) and alphabetically

### Error Handling

```cpp
// Use ASSERT/ASSERT_EQ/EXPECT_EQ in tests
ASSERT_TRUE(condition);
EXPECT_EQ(actual, expected);

// In production code:
ACE_ASSERT(condition, "descriptive message");
LOG_ERROR("module", "error message: %s", detail.c_str());
```

- Use `ACE_ASSERT` for critical assertions
- Prefer error codes or exceptions where appropriate
- Log errors with context using `LOG_ERROR`, `LOG_DEBUG`, etc.

### Testing

- Tests located in `src/test/`
- Uses Google Test framework (`gtest`)
- Mocks available in `src/test/mocks/`
- Test filenames: `<Component>Test.cpp`
- Test functions: `TEST(TestCaseName, TestName)` or `TEST_F(TestCase, TestName)`

**Example:**
```cpp
#include "Formulas.h"
#include "gtest/gtest.h"

TEST(FormulasTest, GetGrayLevel)
{
    EXPECT_EQ(GetGrayLevel(0), 0);
    EXPECT_EQ(GetGrayLevel(80), 71);
}
```

### CMake Best Practices

- Build with `-DBUILD_TESTING=ON` to enable tests
- Use `acore.sh compiler <command>` for builds
- Key commands: `build`, `clean`, `configure`, `compile`
- Source grouping is handled by `GroupSources.cmake`

### Configuration

- Config files: `worldserver.conf`, `authserver.conf`, `playerbots.conf`
- Environment variables override config (prefix: `AC_`, `AC_AI_PLAYERBOT_`)
- Config values use dot notation: `Rate.XP.Kill`, `Bot.Enable`

## Playerbots Module Specifics

The `mod-playerbots` module extends AzerothCore with AI-controlled bots:

- **Bot types:** Random bots, alt characters, raid bots
- **Config:** `modules/mod-playerbots/conf/playerbots.conf`
- **Commands:** `!bot add`, `!bot remove`, `!bot list` in-game
- **Key classes:** `PlayerbotAI`, `PlayerbotAIConfig`, `BotCheatMask`

## Important Notes

- This is the `Playerbot` branch which tracks upstream with playerbots support
- Code follows AzerothCore C++ standards (see `src/cmake/macros/`)
- All tests must pass before merge (CI: GitHub Actions)
- Blizzlike gameplay is the primary goal
- Modules can be built statically or dynamically
- Use precompiled headers for faster builds (`USE_COREPCH`, `USE_SCRIPTPCH`)

## Common Commands Reference

| Task | Command |
|------|---------|
| Clean build | `./acore.sh compiler clean` |
| Configure | `./acore.sh compiler configure` |
| Build | `./acore.sh compiler build` |
| Rebuild | `./acore.sh compiler compile` |
| Run bash tests | `./acore.sh test bash --all` |
| Run core tests | `./acore.sh test core` |
| Full rebuild | `./acore.sh compiler all` |
