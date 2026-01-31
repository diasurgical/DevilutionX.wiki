# Hellfire Lua Refactoring Proposal

## Executive Summary

This document proposes a comprehensive refactoring to eliminate hardcoded `gbIsHellfire` checks throughout the DevilutionX codebase by replacing them with a Lua event-driven architecture. This will make Hellfire functionality a true mod that can be enabled, disabled, or even replaced without modifying C++ code.

## Current State Analysis

### Usage Statistics
- **194 occurrences** of `gbIsHellfire` across **42 files**
- Heaviest usage in:
  - `items.cpp` (41 occurrences)
  - `loadsave.cpp` (35 occurrences)
  - `monster.cpp` (10 occurrences)
  - `pfile.cpp` (9 occurrences)
  - `missiles.cpp` (7 occurrences)

### Current Implementation
The Hellfire mod currently has a minimal Lua implementation:

```lua
local hellfire = require("devilutionx.hellfire")
hellfire.loadData()
hellfire.enable()
```

The `hellfire.enable()` function simply sets `gbIsHellfire = true`, and all game logic remains hardcoded in C++.

## Categories of `gbIsHellfire` Usage

### 1. Content Registration & Availability
**Examples:**
- Item types (oils, new uniques)
- Monster types (Hork Demon, etc.)
- Spell availability (Apocalypse, Nova in single player)
- Quest availability

**Current Pattern:**
```cpp
if (gbIsHellfire && idx >= 114 && idx <= 117) {
    // Hellfire-specific item handling
}

if (!gbIsHellfire) {
    player._pSplLvl[static_cast<uint8_t>(SpellID::Apocalypse)] = 0;
    player._pSplLvl[static_cast<uint8_t>(SpellID::Nova)] = 0;
}
```

### 2. Game Mechanics Variations
**Examples:**
- Item generation algorithms
- Monster difficulty scaling
- Healing mechanics (corpse eating)
- Pricing formulas (Wirt's pricing)

**Current Pattern:**
```cpp
if (gbIsHellfire) {
    monster.hitPoints += (gbIsMultiplayer ? 200 : 100) << 6;
} else {
    monster.hitPoints += 200 << 6;
}

if (gbIsHellfire)
    price -= BoyItem._iIvalue / 4;  // 25% discount
else
    price += BoyItem._iIvalue / 2;  // 50% markup
```

### 3. Save/Load Format Differences
**Examples:**
- Additional save fields in Hellfire
- Item serialization differences
- Quest data format

**Current Pattern:**
```cpp
if (gbIsHellfireSaveGame) {
    player.pDungMsgs2 = file.NextLE<uint8_t>();
} else {
    player.pDungMsgs2 = 0;
    file.Skip(1);
}
```

### 4. UI/Menu Elements
**Examples:**
- Menu options
- Store inventory
- Help text

### 5. Data Validation
**Examples:**
- Item availability checks
- Spell validity
- Monster spawn conditions

## Proposed Architecture

### Phase 1: Event-Based Content Registration

#### New Lua Events

Create events that allow mods to register or modify content:

```lua
-- New events to add to devilutionx/events.lua
events.RegisterItems = CreateEvent()          -- Register additional items
events.RegisterMonsters = CreateEvent()       -- Register additional monsters
events.RegisterSpells = CreateEvent()         -- Register additional spells
events.ModifyItemGeneration = CreateEvent()   -- Modify item generation rules
events.ModifyMonsterStats = CreateEvent()     -- Modify monster statistics
events.ModifyPricing = CreateEvent()          -- Modify store pricing
events.ModifyGameMechanics = CreateEvent()    -- Modify core game mechanics
events.ValidateContent = CreateEvent()        -- Validate content availability
events.SaveGameFormat = CreateEvent()         -- Determine save format
events.LoadGameFormat = CreateEvent()         -- Determine load format
```

#### Hellfire Mod Implementation Example

```lua
local hellfire = require("devilutionx.hellfire")
local events = require("devilutionx.events")
local items = require("devilutionx.items")
local monsters = require("devilutionx.monsters")

-- Load Hellfire assets
hellfire.loadData()

-- Register Hellfire-specific content
events.RegisterItems.add(function()
    -- Register oils and new uniques
    items.register({
        id = "IDI_OIL_ACCURACY",
        -- ... item properties
    })
end)

events.RegisterSpells.add(function()
    -- Enable Apocalypse and Nova in single player
    spells.enable(SpellID.Apocalypse)
    spells.enable(SpellID.Nova)
end)

-- Modify game mechanics
events.ModifyMonsterStats.add(function(monster, difficulty)
    if difficulty == Difficulty.Nightmare then
        if multiplayer then
            monster.maxHitPoints = monster.maxHitPoints + (100 << 6)
        else
            monster.maxHitPoints = monster.maxHitPoints + (50 << 6)
        end
    elseif difficulty == Difficulty.Hell then
        if multiplayer then
            monster.maxHitPoints = monster.maxHitPoints + (200 << 6)
        else
            monster.maxHitPoints = monster.maxHitPoints + (100 << 6)
        end
    end
end)

-- Modify pricing
events.ModifyPricing.add(function(item, basePrice, vendor)
    if vendor == "wirt" then
        -- Hellfire: 25% discount
        return basePrice - math.floor(basePrice / 4)
    end
    return basePrice
end)

-- Modify corpse eating mechanics
events.ModifyGameMechanics.add(function(mechanic, context)
    if mechanic == "corpse_eating" then
        local monster = context.monster
        local mMaxHP = monster.maxHitPoints
        monster.hitPoints = math.min(
            monster.hitPoints + math.floor(mMaxHP / 8),
            monster.maxHitPoints
        )
        -- Stop eating at max HP (Hellfire behavior)
        if monster.hitPoints >= monster.maxHitPoints then
            monster.goal = MonsterGoal.Normal
        end
    end
end)
```

### Phase 2: Query System for Dynamic Checks

Instead of hardcoded boolean checks, implement a query system:

#### C++ Side

```cpp
// New API in lua/lua_api.hpp
namespace devilution {

template<typename T>
std::optional<T> LuaQuery(std::string_view queryName, const sol::object& context = sol::nil);

bool LuaQueryBool(std::string_view queryName, const sol::object& context = sol::nil);

// Example usage
bool isHellfireActive = LuaQueryBool("hellfire.active");
std::optional<int> itemLimit = LuaQuery<int>("hellfire.item_types_count");
```

#### Lua Side

```lua
local queries = require("devilutionx.queries")

-- Register query handlers
queries.register("hellfire.active", function()
    return true  -- Hellfire mod sets this
end)

queries.register("hellfire.item_types_count", function()
    return 52  -- ITEMTYPES for Hellfire
end)

queries.register("content.spell_available", function(spellId)
    -- Check if spell is available based on loaded mods
    return hellfireLoaded or spellId not in {SpellID.Apocalypse, SpellID.Nova}
end)
```

### Phase 3: Strategy Pattern for Behavior Variations

For complex behavioral differences, use a strategy/policy pattern:

```cpp
// New system in Source/strategies/
class GameMechanicsStrategy {
public:
    virtual ~GameMechanicsStrategy() = default;
    virtual int CalculateMonsterHP(Monster& monster, Difficulty diff) = 0;
    virtual int CalculateWirtPrice(const Item& item, int basePrice) = 0;
    virtual bool ShouldStopEating(const Monster& monster) = 0;
};

// Default (Diablo) strategy
class DiabloStrategy : public GameMechanicsStrategy {
    // Original Diablo behavior
};

// Hellfire strategy (loaded from Lua)
class LuaStrategy : public GameMechanicsStrategy {
    // Calls Lua event handlers
};

// Global instance
extern std::unique_ptr<GameMechanicsStrategy> g_mechanicsStrategy;
```

### Phase 4: Save/Load Format Registry

Handle save format differences through a versioning system:

```cpp
// In loadsave.cpp
enum class SaveFormat {
    Diablo,
    Hellfire,
    Custom
};

struct SaveFormatHandler {
    std::string name;
    std::function<void(SaveHelper&, Player&)> save;
    std::function<void(LoadHelper&, Player&)> load;
};

std::unordered_map<SaveFormat, SaveFormatHandler> g_saveFormats;

// Register from Lua
void RegisterSaveFormat(std::string_view name, sol::function saveFn, sol::function loadFn) {
    // ...
}
```

## Implementation Roadmap

### Milestone 1: Infrastructure (Weeks 1-2)
1. Implement new Lua event types
2. Create query system
3. Add Lua bindings for necessary C++ types
4. Create migration utilities

### Milestone 2: Content Registration (Weeks 3-4)
1. Refactor item registration (~41 occurrences)
2. Refactor spell availability
3. Refactor monster registration
4. Move Hellfire-specific content to Lua

### Milestone 3: Game Mechanics (Weeks 5-6)
1. Implement strategy pattern
2. Refactor monster mechanics (~10 occurrences)
3. Refactor item generation
4. Refactor pricing and stores

### Milestone 4: Save/Load (Weeks 7-8)
1. Implement save format registry (~35 occurrences)
2. Create compatibility layer
3. Test save/load across versions
4. Document format changes

### Milestone 5: Testing & Polish (Weeks 9-10)
1. Comprehensive testing with/without Hellfire
2. Performance optimization
3. Documentation
4. Migration guide for other mods

## Benefits

### Modularity
- Hellfire becomes a true optional mod
- Other expansions can be created without C++ changes
- Mix and match different mod features

### Maintainability
- Less branching in C++ code
- Clearer separation of concerns
- Easier to understand and debug

### Extensibility
- Community can create alternative "Hellfire-like" mods
- Easier to experiment with balance changes
- Can enable/disable specific Hellfire features

### Testing
- Test Diablo and Hellfire modes independently
- Easier to isolate bugs
- Better code coverage

## Challenges & Risks

### Performance
**Risk:** Lua calls add overhead
**Mitigation:**
- Cache query results where possible
- Use bulk operations for content registration
- Profile and optimize hot paths
- Consider JIT compilation for critical paths

### Compatibility
**Risk:** Breaking existing saves/mods
**Mitigation:**
- Maintain backward compatibility layer
- Version save files appropriately
- Provide migration tools
- Thorough testing

### Complexity
**Risk:** Initial implementation is complex
**Mitigation:**
- Incremental migration (phase by phase)
- Maintain parallel implementations during transition
- Comprehensive documentation
- Code reviews at each milestone

### API Design
**Risk:** Getting the Lua API wrong
**Mitigation:**
- Prototype with a few use cases first
- Get community feedback early
- Keep APIs flexible but not too broad
- Document design decisions

## Proof of Concept

### Example: Refactoring Wirt's Pricing

**Before:**
```cpp
// In stores.cpp
int price = BoyItem._iIvalue;
if (gbIsHellfire)
    price -= BoyItem._iIvalue / 4;
else
    price += BoyItem._iIvalue / 2;
```

**After (C++):**
```cpp
// In stores.cpp
int basePrice = BoyItem._iIvalue;
int price = LuaQueryInt("vendor.calculate_price", 
    sol::make_object(lua, "wirt"),
    sol::make_object(lua, &BoyItem),
    sol::make_object(lua, basePrice)
).value_or(basePrice);
```

**After (Lua - Hellfire mod):**
```lua
-- In mods/Hellfire/lua/mods/Hellfire/init.lua
local queries = require("devilutionx.queries")

queries.register("vendor.calculate_price", function(vendor, item, basePrice)
    if vendor == "wirt" then
        -- Hellfire gives a discount
        return basePrice - math.floor(basePrice / 4)
    end
    return basePrice
end)
```

**After (Lua - Diablo mod):**
```lua
-- In default Diablo behavior
local queries = require("devilutionx.queries")

queries.register("vendor.calculate_price", function(vendor, item, basePrice)
    if vendor == "wirt" then
        -- Diablo charges a markup
        return basePrice + math.floor(basePrice / 2)
    end
    return basePrice
end)
```

## Alternative Approaches Considered

### 1. Plugin System (Rejected)
**Why:** More complex than needed, overkill for this use case

### 2. Preprocessor Macros (Rejected)
**Why:** Doesn't achieve runtime modularity, harder to maintain

### 3. Virtual Class Hierarchy (Rejected)
**Why:** Too rigid, doesn't allow runtime configuration

### 4. Configuration File (Rejected)
**Why:** Not flexible enough for complex behaviors

## Conclusion

This refactoring will transform Hellfire from a compile-time feature into a first-class mod, demonstrating the power of DevilutionX's Lua modding system. While the initial implementation requires significant effort, the long-term benefits in modularity, maintainability, and extensibility make it worthwhile.

The phased approach allows for incremental progress and early validation of the architecture. Each phase delivers tangible value and can be tested independently.

## Next Steps

1. **Review & Feedback:** Gather feedback from core team and community
2. **Prototype:** Implement proof of concept for 1-2 categories
3. **Benchmark:** Measure performance impact of Lua calls
4. **Refine API:** Adjust Lua API based on prototype learnings
5. **Begin Implementation:** Start with Milestone 1

## Appendix A: Affected Files

### High Priority (10+ occurrences)
- `Source/items.cpp` (41)
- `Source/loadsave.cpp` (35)
- `Source/monster.cpp` (10)

### Medium Priority (5-9 occurrences)
- `Source/pfile.cpp` (9)
- `Source/missiles.cpp` (7)
- `Source/stores.cpp` (4)

### Low Priority (1-4 occurrences)
- All other 36 files with 1-4 occurrences each

## Appendix B: Lua API Extensions Needed

### New Modules
- `devilutionx.queries` - Query system
- `devilutionx.content` - Content registration
- `devilutionx.saveformat` - Save format handling

### Extended Modules
- `devilutionx.items` - Add registration methods
- `devilutionx.monsters` - Add registration methods
- `devilutionx.spells` - Add enable/disable methods
- `devilutionx.hellfire` - Expand beyond just enable()

### New Events
- `RegisterItems`
- `RegisterMonsters`
- `RegisterSpells`
- `ModifyItemGeneration`
- `ModifyMonsterStats`
- `ModifyPricing`
- `ModifyGameMechanics`
- `ValidateContent`
- `SaveGameFormat`
- `LoadGameFormat`

## Appendix C: Performance Considerations

### Hot Paths to Watch
1. Item generation (called frequently during gameplay)
2. Monster stat calculations (called at spawn)
3. Combat calculations (if any Hellfire-specific logic)

### Optimization Strategies
1. **Caching:** Cache query results for static queries
2. **Batch Operations:** Register content in batches at startup
3. **Native Paths:** Keep hot paths in C++ with Lua override option
4. **Lazy Evaluation:** Defer Lua calls until actually needed

### Benchmarking Targets
- No more than 5% performance regression in item generation
- No more than 1% regression in combat frame rate
- Save/load times should remain within 10% of current

## Appendix D: Migration Checklist

For each `gbIsHellfire` check:

- [ ] Identify category (content, mechanics, save/load, UI, validation)
- [ ] Determine appropriate event or query
- [ ] Create Lua API if needed
- [ ] Implement C++ side
- [ ] Implement Hellfire mod side
- [ ] Implement Diablo default side (if needed)
- [ ] Add tests
- [ ] Update documentation
- [ ] Remove original `gbIsHellfire` check