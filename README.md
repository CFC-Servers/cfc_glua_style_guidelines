# CFC Glua Style Guidelines

A set of guidelines to help keep your GLua code Clean and Cool 😎

---

:construction_worker: For CFC Members and Contributors

Please adhere to these rules in our repositories. Your PR will be automatically blocked if it does not meet the style guidelines.

:cowboy_hat_face: For Non-CFC Members

Feel free to use these guidelines as you see fit! We believe they help maintain and share code effectively.

If you disagree with some guidelines, that's okay! The most important principle is **consistency**. If you choose to follow or ignore certain rules, ensure you do so **consistently** throughout your code. 👍

---

# Glossary
 - [**Tooling**](#tooling)
   - [GLuaLint](#glualint)

 - [**Spacing**](#spacing)
   - [Around operators](#spaces-around-operators)
   - [Inside parentheses](#spaces-inside-parentheses-and-curly-braces-if-they-contain-content)
   - [After commas](#spaces-after-commas)
   - [Indentation](#indentation-should-be-done-with-4-spaces)
   - [Inside square brackets](#no-spaces-inside-square-brackets)
   - [Comments](#single-space-after-comment-operators-and-before-them-if-not-at-start-of-line)

 - [**Newlines**](#newlines)
   - [Limits](#never-have-more-than-2-newlines)
   - [Top-level blocks](#top-level-blocks-should-have-either-1-or-2-newlines-between-them)
   - [Nested blocks](#non-top-level-blockslines-should-never-have-more-than-1-newline-between-them)
   - [Returns](#returns-should-have-one-newline-before-them-unless-the-codeblock-is-only-one-line)
   - [Chunking](#code-should-be-split-into-manageable-chunks-using-a-single-new-line)

 - [**GLua**](#gmod-lua-additions)
   - [GMod Operators](#do-not-use-gmod-operators------)
   - [GMod Comments](#do-not-use-gmod-style-comments----and--)
   - [Continue](#the-use-of-continue-should-be-avoided-if-possible)

 - [**Naming**](#naming-conventions)
   - [Local variables and functions](#local-variables-and-functions-should-always-be-written-in-camelcase)
   - [Constants](#constants-should-be-written-in-screaming_snake)
   - [Globals](#global-variables-should-be-written-in-pascalcase)
   - [Methods](#methods-for-objects-should-be-written-in-pascalcase)
   - [Table keys](#table-keys)
   - [Throwaway variable](#use-_-as-a-variable-for-values-that-will-not-be-used)
   - [Hooks](#hook-naming)

 - [**General**](#general)
   - [Quotations](#quotations)
   - [Parentheses](#do-not-use-redundant-parentheses)
   - [Multiline Tables](#multiline-tables)
   - [Multiline Function calls](#multiline-function-calls)
   - [Return early](#return-early-from-functions)
   - [Magic numbers](#magic-numbers-should-be-pulled-out-into-meaningful-variables)
   - [Complex expressions](#complex-expressions-should-be-written-on-multiple-lines-with-meaningful-variable-names)
   - [Semicolons](#never-use-semicolons)
   - [Constants](#make-use-of-existing-constants-where-possible)
   - [Long Conditions](#unnecessarily-long-conditions-should-be-avoided)
   - [Line length](#lines-should-be-around-110-characters-long-at-the-most)

 - [**Numbers**](#numbers)
   - [Leading zeros on decimals](#prefer-decimals-with-leading-0s)
   - [Leading zeros on whole numbers](#prefer-whole-numbers-without-leading-0s)
   - [Trailing zeros on decimals](#prefer-decimals-with-no-trailing-0s)

 - [**Comments**](#comments)
   - [Useless Comments](#do-not-add-useless-comments)
 - [**General Practices**](#general-practices)
   - [Unnecessary `IsValid`](#avoid-unnecessary-isvalidisvalid-checks)
   - [Vararg `print`](#use-varargs-when-calling-print-with-multiple-values)
   - [Redundant `tostring`](#avoid-using-tostring-on-numbers-when-concatenating)

---

# Tooling
## GLuaLint
Use GLuaLint (GLuaFixer) as your linter. There are plugins available for most major editors.

GLuaFixer: https://github.com/FPtje/GLuaFixer

Use CFC's GLuaFixer config, found here: https://cfc.gg/configs/gluafixer/glualint.json

---

# Spacing
Most of the spacing rules below are convention rather than correctness, and GLuaLint will enforce them for you. They exist so that every CFC repository looks the same.

## Spaces around operators

  **Good**
  ```lua
  local x = a * b + c
  ```

  **Bad**
  ```lua
  local x = a* b+c
  ```
## Spaces inside parentheses and curly braces if they contain content

  **Good**
  ```lua
  local x = ( 3 * myFunc() ) + 5
  local data = { 5, {} }
  ```

  **Bad**
  ```lua
  local x = (3 * myFunc( )) + 5
  local data = {5, { }}
  ```
## Spaces after commas

  **Good**
  ```lua
  myFunc( 10, { 3, 5 } )
  ```

  **Bad**
  ```lua
  myFunc( 10,{ 3,5 } )
  ```
## Indentation should be done with 4 spaces

  **Good**
  ```lua
  if cond then
      myFunc()
  end
  ```

  **Bad**
  ```lua
  if cond then
    myFunc()
  end
  ```
## No spaces inside square brackets

  **Good**
  ```lua
  local val = tab[5] + tab[3]
  local val2 = tab[5 * 3]
  ```

  **Bad**
  ```lua
  local val = tab[ 5 ] + tab[ 3 ]
  local val2 = tab[ 5 * 3 ]
  ```
## Single space after comment operators and before them if not at start of line

  **Good**
  ```lua
  -- This is a good comment
  local a = 3 -- This is also good
  ```

  **Bad**
  ```lua
  --This comment doesn't have a space before it
  local a = 3-- This comment starts too close to the 3
  ```

---

# Newlines
## Never have more than 2 newlines

  **Good**
  ```lua
  local config = GM.Config


  function GM:Think()
      -- do thing
  end
  ```

  **Bad**
  ```lua
  local config = GM.Config



  function GM:Think()
      -- do thing
  end
  ```
## Top level blocks should have either 1 or 2 newlines between them

  **Good**
  ```lua
  local config = GM.Config


  function GM:Think()
      -- do thing
  end
  ```

  **Bad**
  ```lua
  local config = GM.Config
  function GM:Think()
      -- do thing
  end
  ```
## Non top level blocks/lines should never have more than 1 newline between them

  **Good**
  ```lua
  function test()
      local a = 3

      print( a )
  end
  ```

  **Bad**
  ```lua
  function test()
      local a = 3


      print( a )
  end
  ```
## Returns should have one newline before them unless the codeblock is only one line

  **Good**
  ```lua
  function test()
      local a = 3

      return a
  end

  function test2()
      return 3
  end
  ```

  **Bad**
  ```lua
  function test()
      local a = 3
      return a
  end
  ```
## Code should be split into manageable chunks using a single new line

  **Good**
  ```lua
  function CFCNotifications.resolveFilter( filter )
      if type( filter ) == "Player" then
          filter = { filter }
      end

      if type( filter ) == "table" then
          filter = fWrap( filter )
      end

      filter = filter or player.GetAll
      local players = filter()

      if type( players ) == "Player" then
          players = { players }
      end

      if not players then players = player.GetAll() end

      return players
  end
  ```

  **Bad, far too dense and difficult to read at a glance**
  ```lua
  function CFCNotifications.resolveFilter( filter )
      if type( filter ) == "Player" then
          filter = { filter }
      end
      if type( filter ) == "table" then
          filter = fWrap( filter )
      end
      filter = filter or player.GetAll
      local players = filter()
      if type( players ) == "Player" then
          players = { players }
      end
      if not players then players = player.GetAll() end
      return players
  end
  ```

---

# Gmod lua additions
## Do not use GMod operators ( `&&` `||` `!` `!=` )

GMod accepts these C-style operators on top of standard Lua, but standard Lua tooling doesn't. Highlighters won't show them properly, and linters will flag them.

  **Good**
  ```lua
  if not IsValid( ent ) or ent:Health() <= 0 then return end
  ```

  **Bad, highlighters and linters don't handle these operators**
  ```lua
  if !IsValid( ent ) || ent:Health() <= 0 then return end
  ```
## Do not use GMod style comments ( `/* */` and `//` )

Same reasoning as the operators above.

  **Good**
  ```lua
  --[[
    The weapon isn't valid on the tick a player spawns,
    so delay the loadout by one tick
  ]]
  timer.Simple( 0, function() ply:Give( "weapon_crowbar" ) end )
  ```

  **Bad, highlighters and linters don't handle these comments**
  ```lua
  /*
    The weapon isn't valid on the tick a player spawns,
    so delay the loadout by one tick
  */
  timer.Simple( 0, function() ply:Give( "weapon_crowbar" ) end ) // Delay by one tick
  ```
## The use of continue should be avoided if possible

`continue` is a GMod-specific keyword with no standard Lua equivalent, and its implementation [is prone to errors when used in repeat-until loops](https://wiki.facepunch.com/gmod/Specific_Operators). Inverting the condition usually reads just as well:

  **Good**
  ```lua
  for _, ent in pairs( tab ) do
      if IsValid( ent ) then
          ent:Remove()
      end
  end
  ```

  **Bad, uses GMod's flawed `continue` where an inverted condition works**
  ```lua
  for _, ent in pairs( tab ) do
      if not IsValid( ent ) then continue end
      ent:Remove()
  end
  ```

  When the condition is more complicated, extract the loop body into a function and rely on early returns instead
  ```lua
  local function processItem( item )
      if not IsValid( item ) then return end
      if not item:IsReady() then return end

      item:Process()
  end

  for _, item in ipairs( tab ) do
      processItem( item )
  end
  ```

---

# Naming conventions
CFC uses casing to communicate scope:

- `camelCase` for locals
- `PascalCase` for globals
- `SCREAMING_SNAKE` for constants

## Local variables and functions should always be written in camelCase

  **Good**
  ```lua
  local spawnDelay = 5
  local closestPlayer = findClosestPlayer( ply:GetPos() )
  ```

  **Bad, these don't read as locals**
  ```lua
  local SpawnDelay = 5
  local closest_player = findClosestPlayer( ply:GetPos() )
  ```
## Constants should be written in SCREAMING_SNAKE

SCREAMING_SNAKE matches the casing of GMod's own constants ( `NOTIFY_GENERIC`, `FCVAR_ARCHIVE` ), but it comes at a readability loss, so choose between it and camelCase as appropriate.

  **Good**
  ```lua
  local SPAWN_PROTECT_TIME = 10
  local DROP_INTERVAL = 30

  timer.Simple( SPAWN_PROTECT_TIME, function()
      removeProtection( ply )
  end )
  ```

  **Bad, constants written as plain locals**
  ```lua
  local spawnProtectTime = 10
  local dropInterval = 30
  ```
## Global variables should be written in PascalCase

PascalCase makes globals easy to tell apart from locals.

  **Good**
  ```lua
  WeaponRack = WeaponRack or {}

  function WeaponRack.Init()
  end
  ```

  **Bad, these don't read as globals**
  ```lua
  weaponRack = {}
  weapon_rack = {}
  ```
## Methods for objects should be written in PascalCase

This is convention, matching the engine's method naming ( `Entity:Remove()`, `Player:AddFrags()` ).

  **Good**
  ```lua
  local Vehicle = {}
  Vehicle.__index = Vehicle

  function Vehicle:Refuel()
      self.fuel = self.fuelCapacity
  end
  ```

  **Bad, doesn't match the engine's method naming**
  ```lua
  function Vehicle:refuel()
      self.fuel = self.fuelCapacity
  end
  ```
## Table keys
### Table keys should only contain `a-z A-Z 0-9` and `_`/`.`, and they should not start with `0-9`

  **Good**
  ```lua
  myTable.myValue = 4
  ```

  **Bad, accessing the table value requires brackets and quotes because of the hyphen**
  ```lua
  myTable["my-value"] = 4
  ```
## Use `_` as a variable for values that will not be used

We don't allow unused variables, so use `_` when a function returns values you don't need.

  **Good**
  ```lua
  for _, ply in pairs( player.GetAll() ) do
      local _, shouldKill = ply:GetKillData()

      if shouldKill then
          ply:Kill()
      end
  end
  ```

  **Bad, `k` and `canKill` aren't used**
  ```lua
  for k, ply in pairs( player.GetAll() ) do
      local canKill, shouldKill = ply:GetKillData()

      if shouldKill then
          ply:Kill()
      end
  end
  ```
## Hook naming:

The `Organization` prefix keeps identifiers unique between addons, and makes them easy to trace on a live server. When you're debugging hooks, timers, or net messages, `ORG_MyAddon_CleanupProps` tells you which addon it came from.

  - Hook identifiers should be named as such `Organization_AddonName_HookPurpose`
  - The hook event name should not be included in the identifier.
    For example, you should not do `ORG_MyAddon_OnDisconnect` or even `ORG_MyAddon_CleanupPropsOnDisconnect`. But `ORG_MyAddon_CleanupProps` would be appropriate. The "HookPurpose" should state what a function does without restating information provided by the event name.
  - Hook event names should be named as such `Organization_EventName`

---

# General
## Quotations
### You may use single or double quotes, but be consistent

Single and double quotes are interchangeable in Lua, so mixing them is just sloppy. Pick one and stick with it.

  **Good, quote usage is consistent**
  ```lua
  ply:ChatPrint( "The round ends in " .. timeLeft .. " seconds" )
  ```

  **Bad, quotes are mixed for no reason**
  ```lua
  ply:ChatPrint( "The round ends in " .. timeLeft .. ' seconds' )
  ```
## Do not use redundant parentheses

  **Good**
  ```lua
  if x == y then
  ```

  **Bad, these parentheses are not necessary**
  ```lua
  if ( x == y ) then
  ```
### Redundant parentheses may be used if they make the order of operations clear. The author should use their best judgment
  It's important for the author to remember who their target audience is. Not every reader will be good with maths, and it can be helpful to make equations easy to follow

  **Acceptable**
  ```lua
  local amount = ( quantity * modifier ) + baseAmount
  ```

  **Unsavory, but fine**
  ```lua
  local amount = quantity * modifier + baseAmount
  ```

## Multiline tables
### Elements should begin on the next line and the last line should contain only a closing bracket. Elements inside should be indented once

One element per line also keeps git history clean: adding or changing a key shows up as a one-line diff instead of rewriting a shared line.

  **Good**
  ```lua
  local weaponData = {
      class = "weapon_crowbar",
      damage = 25,
      delay = 0.4,
      automatic = false
  }
  ```

  **Fine, if both the keys and values are short, it's acceptable to keep them in one line**
  ```lua
  local weaponData = { class = "weapon_crowbar", damage = 25 }
  ```

  **Bad, the indentation is inconsistent**
  ```lua
  local weaponData = { class = "weapon_crowbar", damage = 25,
      delay = 0.4, automatic = false }
  ```

## Multiline function calls
### Multiline function calls should follow the same guidelines as Multiline tables
  **Good**
  ```lua
  timer.Create(
      "CFC_DropOffer_" .. ply:SteamID64(),
      DROP_OFFER_DELAY,
      1,
      function()
          giveDropOffer( ply )
      end
  )
  ```

  **Bad, this indentation is inconsistent (and objectively wrong)**
  ```lua
  timer.Create( "CFC_DropOffer_" .. ply:SteamID64(),
      DROP_OFFER_DELAY, 1, function() giveDropOffer( ply ) end )
  ```
## Return early from functions

Guard clauses keep the main path of the function at a single indentation level. Wrapping the body in conditions instead nests the important code one level deeper with every added check.

  **Good**
  ```lua
  function giveSpawnItems( ply )
      if not ply:Alive() then return end
      if ply:Team() ~= TEAM_BUILDER then return end

      ply:Give( "weapon_crowbar" )
      ply:Give( "gmod_tool" )
  end
  ```

  **Bad, the main path is buried a level deep, and the wrapping only grows as checks are added**
  ```lua
  function giveSpawnItems( ply )
      if ply:Alive() then
          if ply:Team() == TEAM_BUILDER then
              ply:Give( "weapon_crowbar" )
              ply:Give( "gmod_tool" )
          end
      end
  end
  ```
## "Magic numbers" should be pulled out into meaningful variables

A bare number forces the reader to guess what it measures. A named constant doesn't.

  **Good**
  ```lua
  local REVIVE_DELAY = 5

  timer.Simple( REVIVE_DELAY, function()
      revivePlayer( ply )
  end )
  ```

  **Bad, `5` could be seconds, units, or an index**
  ```lua
  timer.Simple( 5, function()
      revivePlayer( ply )
  end )
  ```
## Complex expressions should be written on multiple lines with meaningful variable names

  **Good, each step of the equation is named and done individually. The math is easy to follow**
  ```lua
  local widthModifier = amount * damageMult
  local age = 1 - lifetime / duration
  local width = widthModifier * age
  ```

  **Bad, this math is difficult to figure out from a glance**
  ```lua
  local width = ( amount * 5 ) * ( 1 - lifetime / duration )
  ```
## Never use semicolons
### Semicolons provide no functional value in Lua. While they can be used to delimit table items, a comma is preferred

  **Good**
  ```lua
  local a = 3
  print( a )

  return a
  ```

  **Bad, this exclusively makes the code harder to read**
  ```lua
  local a = 3; print( a );

  return a;
  ```
## Make use of existing constants where possible

  **Good**
  ```lua
  x = y * math.pi
  radians = math.rad( deg )
  ```

  **Bad, the meaning of `3.142` may not be immediately clear. It also suffers a loss in precision compared to `math.pi`**
  ```lua
  x = y * 3.142
  radians = deg * ( 3.142 / 180 )
  ```
## Unnecessarily long conditions should be avoided
### Conditions can be pulled out into meaningful variable names to avoid this

  **Good, each check is named, so the condition reads like a sentence**
  ```lua
  local doorOwner = door:GetDoorOwner()
  local isUnowned = doorOwner == nil
  local canAfford = ply:GetMoney() >= DOOR_PRICE
  local isNearby = ply:GetPos():DistToSqr( door:GetPos() ) < MAX_USE_DISTANCE_SQR

  if isUnowned and canAfford and isNearby then
      door:SellTo( ply )
  end
  ```

  **Bad, every check has to be decoded in place, and it's easy to lose track of what `and` is combining**
  ```lua
  if door:GetDoorOwner() == nil and ply:GetMoney() >= DOOR_PRICE and ply:GetPos():DistToSqr( door:GetPos() ) < MAX_USE_DISTANCE_SQR then
      door:SellTo( ply )
  end
  ```
## Lines should be around 110 characters long at the most
### This isn't a hard limit, there are plenty of valid exceptions

Long lines are a code smell. They wrap or scroll in side-by-side diffs, and a line that long can usually be split into multiple, better-named pieces (see [long conditions](#unnecessarily-long-conditions-should-be-avoided)).

  **Good**
  ```lua
  local wep = ply:GetActiveWeapon()
  local isHoldingCrowbar = IsValid( wep ) and wep:GetClass() == "weapon_crowbar"

  if IsValid( ply ) and ply:Alive() and isHoldingCrowbar then
      ply:AddFrags( 1 )
  end
  ```

  **Bad, this line is too long and does three jobs at once**
  ```lua
  if IsValid( ply ) and ply:Alive() and IsValid( ply:GetActiveWeapon() ) and ply:GetActiveWeapon():GetClass() == "weapon_crowbar" then ply:AddFrags( 1 ) end
  ```

---

# Numbers
## Prefer decimals with leading 0s
### While you can omit a zero in decimals in the range of 0-1, it's an antipattern and a one-off exception when compared to decimals outside of said range

**Good**
```lua
local num = 0.69
```

**Bad, while the 0 is implied, it can make it harder to parse at a glance**
```lua
local num = .69
```

## Prefer whole numbers without leading 0s
### Lua numbers can technically be prefixed with as many 0s as you'd like, but in most cases it's completely unnecessary

**Good**
```lua
local factor = 420
```

**Bad, just why?**
```lua
local factor = 00420
```

## Prefer decimals with no trailing 0s
### Except in cases where the trailing 0s make it easier to understand the values (e.g. when you have a column of configurable decimals with varying precision), there is no reason to include them and could confuse the reader

**Good**
```lua
local decimal = 0.2
```

**Bad**
```lua
local decimal = 0.200
```

---

# Comments
## Do not add useless comments
### Good variable and function names can make comments unnecessary. Strive for self commenting code. Save comments for complicated code that may not be clear on its own

  **Good**
  ```lua
  for _, ply in pairs( players ) do
      print( ply )
      if ply:Alive() then ply:Kill() end
  end
  ```

  **Bad, the code explains itself without comments**
  ```lua
  for _, v in pairs( stuff ) do -- loop through players
      print( v ) -- print the player
      if v:Alive() then v:Kill() end -- kill player if player is alive
  end
  ```

---

# General Practices
## Avoid unnecessary `IsValid`/`:IsValid()` checks
### While these functions are relatively low-cost on their own, they still add overhead in places where it may not be necessary
Developers have been conditioned to pepper these checks anywhere-and-everywhere to avoid `Attempt to index NULL` errors.
If you know an Entity can become `NULL`, first try to remedy the underlying issue that causes it. Only rely on `IsValid` if the situation is outside of your control (i.e. delayed timer actions).


**Good, IsValid is only used in pieces of code that we can't avoid, and isn't used in places that add no value**
```lua
net.Receive( "my_net_message", function( _, ply )
    -- No IsValid check is needed here, Players cannot become invalid at this point
    ply:ChatPrint( "Starting the process now..." )
    local steamID64 = ply:SteamID64()

    timer.Create( "delayed_action_" .. steamID64, 5, 1, function()
        -- IsValid check is required here because the Player may have disconnected before this timer triggers
        if not IsValid( ply ) then return end
        ply:DoAction()

        timer.Create( "delayed_action_step2_" .. steamID64, 5, 1, function()
            -- No IsValid check is needed here because we already saved the data we need from their Player object
            Database:UpdatePlayer( steamID64, true )
        end )
    end )
end )
```

**Bad, IsValid is used in a hook where it's impossible for the Player to have become invalid**
```lua
hook.Add( "PlayerCanSuicide", "check_suicide", function( ply )
    if not IsValid( ply ) then return end
    if ply:IsAdminFrozen() then return false end
end )
```

<br>

## Use varargs when calling `print` with multiple values
### `print` accepts any number of varargs, and the values will be automatically spaced out and coerced into strings

**Bad, uses a lot of string concatenation and many `tostring` calls, difficult to read at a glance**
```lua
local function botDebugInfo( bot )
    print( tostring( bot ) .. "  Health: " .. bot:Health() .. " Pos: " .. tostring( bot:GetPos() ) .. " Alive: " .. tostring( bot:Alive() ) .. " Weapon: " .. tostring( bot:GetActiveWeapon() ) .. " Value: " .. tostring( bot:GetNW2Var( "test", nil ) ) )
end
```

**Good, uses `print`'s vararg feature with string casting and auto-spacing**

As an added benefit, it's also able to be split by newlines for easier reading
```lua
local function botDebugInfo( bot )
    print(
        bot,
        "Health:", bot:Health(),
        "Pos:", bot:GetPos(),
        "Alive:", bot:Alive(),
        "Weapon:", bot:GetActiveWeapon(),
        "Value:", bot:GetNW2Var( "test" )
    )
end
```

> [!WARNING]
> The only downside to printing this way is that a tab character is inserted between each entry.
> This is fine if you're only printing a couple of values, but can get difficult to follow if you're printing multiple values.
>
> <details>
> <summary>You can mitigate this issue by using spacer characters:</summary>
> <br>
>
> ```lua
> local function botDebugInfo( bot )
>    print(
>        bot,
>        "Health:", bot:Health(), "|",
>        "Pos:", bot:GetPos(), "|",
>        "Alive:", bot:Alive(), "|",
>        "Weapon:", bot:GetActiveWeapon(), "|"
>        "Value:", bot:GetNW2Var( "test" )
>    )
> end
> ```
>
> With spacers:
> ```
> Player [1][Bot01]   Health:     100 |   Pos:        -642.174744 445.843323 -151.074295  |   Alive:      true        |   Weapon:     Weapon [193][weapon_crowbar]        |   Value:      nil
> ```
>
> Without spacers:
> ```
> Player [1][Bot01]   Health:     100 Pos:        -5225.150391 1630.958984 -95.968750 Alive:      true        Weapon:     Weapon [193][weapon_crowbar]        Value:      nil
> ```
> </details>

<br>

## Avoid using `tostring` on numbers when concatenating
### When concatenating a number to a string, the number is automatically coerced into a string

**Good, relies on the built-in feature of Lua string concatenation**
```lua
for i = 1, #lines do
    local line = lines[i]
    print( "Line #" .. i, line )
end
```

**Bad, `tostring` simply isn't necessary when you're 100% sure that the value is a number**
```lua
for i = 1, #lines do
    local line = lines[i]
    print( "Line #" .. tostring( i ), line )
end
```

<br>

## Verify upvalue names when using `debug.getupvalue` on code you don't control
### Upvalues are fetched by index, so a reorder or rename in the other addon will silently give you the wrong value
If the code belongs to another addon or the base game, check that the returned name matches the one you expect, and bail out if it doesn't.

**Good, the name is checked before the value is used**
```lua
local name, queue = debug.getupvalue( OtherAddon.SendMessage, 2 )
if name ~= "messageQueue" then
    ErrorNoHalt( "Couldn't find OtherAddon's messageQueue upvalue, skipping queue override\n" )
    return
end

queue.maxSize = 500
```

**Bad, assumes the upvalue at index 2 will always be `messageQueue`**
```lua
local _, queue = debug.getupvalue( OtherAddon.SendMessage, 2 )
queue.maxSize = 500
```
