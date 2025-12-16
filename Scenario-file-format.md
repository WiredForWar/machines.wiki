## Conditions
- `TIMER`
- `RESEARCH_COMPLETE`
- [`LOW_UNIT_COUNT`](#unit_count)
- [`HIGH_UNIT_COUNT`](#unit_count)
- `BMU_COUNT`
- `REACHED_LOCATION`
- `VORTEX_FIRED`
- `TECHNICIANS_TREACHERIED`
- `ALL_UNITS_DEAD`
- `ALL_OTHER_RACES_UNITS_DEAD`
- `FIRED_AT`
- `POD_CAPTURED`
- `SCENARIO_FLAG`
- `ANY`
- `ALL`
- `NOT`

### UNIT_COUNT

`LOW_UNIT_COUNT/HIGH_UNIT_COUNT <keyName> RACE <race> <number> <objectType> [<hwLevel>] [<subType>] [<weaponCombo>]`

## Actions
- `REINFORCEMENTS`
- `VOICE_MAIL`
- `CHANGE_RACE`
- `WON`
- `LOST`
- `WON_OR_LOST`
- `PLAY_ANIMATION`
- `ACTIVATE_SQUADRONS`
- `ENABLE_ACTION`
- [`EXPLOSION`](#explosion)
- [`SET_SCENARIO_FLAG`](#set_scenario_flag)
- [`TASK_STATE`](#task_state)

### EXPLOSION
`EXPLOSION AT <number> <number> RANGE <number> DAMAGE <number> SIZE <number>`

### SET_SCENARIO_FLAG
`SET_SCENARIO_FLAG NAME <name>`

### TASK_STATE
`TASK_STATE NUMBER <number> <OPEN|COMPLETE>`
