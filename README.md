# OVS Eyes Scenarios
Open VetSim scenarios incorporating the OVS eyes functionality

## XML Scenario Eyes API Reference

### Placement
`<eyes>` goes inside `<init>` at the global level or inside a `<scene><init>` block.

---

### Symmetric vs Side-Specific

Elements without a `right_`/`left_` prefix apply to both eyes. Side-specific elements override one eye only. Within a block, elements apply in document order — put `<state>` first so per-field overrides follow it.

---

### Neurological State

`<state>` / `<right_state>` / `<left_state>`

Values: `normal`(0) `obtunded`(1) `stuporous`(2) `comatose`(3)

Setting a state automatically applies all field defaults for that state to the affected eye(s). Subsequent elements in the same block override individual fields.

Defaults applied by state:

| state     | lid     | move        | position | blink               | pupil | plr_exposed | plr_consensual | menace       | palpebral    | nystagmus |
|-----------|---------|-------------|----------|---------------------|-------|-------------|----------------|--------------|--------------|-----------|
| normal    | open    | normal      | center   | normal              | 70    | normal      | normal         | normal       | normal       | normal    |
| obtunded  | partial | infreq_slow | center   | partial_infreq_slow | 50    | normal      | normal         | slow_partial | normal       | normal    |
| stuporous | partial | none        | center   | none                | 20    | none        | none           | none         | slow_partial | slow      |
| comatose  | partial | none        | center   | none                | 85    | none        | none           | none         | none         | none      |

---

### Direct Output Fields

- `<lid>` / `<right_lid>` / `<left_lid>`: `open`(0) `partial`(1) `closed`(2)
- `<move>` / `<right_move>` / `<left_move>`: `normal`(0) `infreq_slow`(1) `none`(2) `drift_r`(3) `drift_l`(4) `drift_u`(5) `drift_d`(6)
- `<position>` / `<right_position>` / `<left_position>`: `center`(0) `right`(1) `left`(2) `up`(3) `down`(4)
- `<blink>` / `<right_blink>` / `<left_blink>`: `normal`(0) `infreq_slow`(1) `partial_infreq_slow`(2) `none`(3)
- `<pupil>` / `<right_pupil>` / `<left_pupil>`: integer 5–90

---

### Input Response Fields

- `<plr_exposed>` / `<right_plr_exposed>` / `<left_plr_exposed>`: `normal`(0) `partial`(1) `none`(2)
- `<plr_consensual>` / `<right_plr_consensual>` / `<left_plr_consensual>`: `normal`(0) `partial`(1) `none`(2)
- `<menace>` / `<right_menace>` / `<left_menace>`: `none`(0) `normal`(1) `slow_partial`(2)
- `<palpebral>` / `<right_palpebral>` / `<left_palpebral>`: `none`(0) `normal`(1) `slow_partial`(2)
- `<nystagmus>` / `<right_nystagmus>` / `<left_nystagmus>`: `normal`(0) `slow`(1) `very_slow`(2) `none`(3)

All elements also accept integer values directly (e.g. `<lid>2</lid>`).

---

### Examples

```xml
<!-- Global init: both eyes normal -->
<init>
  <eyes><state>normal</state></eyes>
</init>

<!-- Scene: both eyes stuporous, right pupil overridden -->
<scene><id>2</id>
  <init>
    <eyes>
      <state>stuporous</state>
      <right_pupil>75</right_pupil>
    </eyes>
  </init>
</scene>

<!-- Asymmetric states -->
<eyes>
  <right_state>normal</right_state>
  <left_state>comatose</left_state>
</eyes>
```
