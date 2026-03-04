# Features

## Debuff Timer System

Auto-learns debuff durations from your casts. 335+ spells pre-configured.

```lua
/cast [nodebuff:Moonfire] Moonfire   -- Apply if missing
/cast [debuff:Moonfire<4] Moonfire   -- Refresh if < 4 sec left
/cast Wrath                          -- Filler
```

**Notes:**
- Existence checks (`[nodebuff]`, `[debuff]`) detect ANY debuff on target
- Time-remaining checks (`[debuff:X<5]`) use internal tracking from your casts
- Shared debuffs (Sunder, Faerie Fire) are detected from any source
- [Cursive](https://github.com/pepopo978/Cursive) provides GUID-based tracking with better accuracy (handles target switching, pending casts, debuff cap)

## Combo Point Tracking

Tracks finisher durations (Rip, Rupture, Kidney Shot) accounting for combo points spent.

## Talent & Equipment Modifiers

Automatically adjusts tracked durations for talents (Imp. Gouge, Taste for Blood, etc.) and equipment (Idol of Savagery).

## Special Mechanics (TWoW)

- **Carnage** (Druid): Detects Rip/Rake refresh from Ferocious Bite proc
- **Molten Blast** (Shaman): Flame Shock refresh detection
- **Conflagrate** (Warlock): Immolate reduction tracking
- **Dark Harvest** (Warlock): DoT acceleration compensation

## Macro Syntax Checker

Validates macro syntax and reports errors for unknown conditionals, malformed brackets, unrecognized commands, and more.

```lua
/macrocheck              -- Check all macros
/macrocheck MyMacro      -- Check a specific macro by name
/macrocheck all          -- Check all macros (explicit)
/cleveroid macrocheck 0  -- Disable syntax checker
/cleveroid macrocheck 1  -- Re-enable syntax checker (default)
```

The MacroErrorUI extension also provides real-time visual error feedback directly in the macro editor (error panel below the frame + red line highlights). Incompatible with SuperMacro.
