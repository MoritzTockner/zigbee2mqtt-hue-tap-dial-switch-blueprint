# Zigbee2MQTT - Philips Hue Tap Dial Switch (Optional Low-Latency Fork)

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FMoritzTockner%2Fzigbee2mqtt-hue-tap-dial-switch-blueprint%2Fmain%2Fzigbee2mqtt-philips-hue-tap-dial-switch-by-smarthomegeeks-io.yaml)

Integrate the Philips Hue Tap Dial Switch into Home Assistant to create a
powerful remote control, supporting single tap, double tap, hold, and
conditional rotate functionality — with an optional low-latency mode.

This is a fork of the
[SmartHomeGeeks.io blueprint](https://smarthomegeeks.io/hue-tap-dial-switch/)
([Home Assistant Community post](https://community.home-assistant.io/t/zigbee2mqtt-philips-hue-tap-dial-switch-by-smarthomegeeks-io/696229)).

## What this fork adds

Two new blueprint inputs, both boolean and default `false` — with both
toggles off (i.e. both features on), behaviour and inputs are identical
to upstream:

- **Disable double-tap (low latency)** (`disable_double_tap`)
- **Disable hold** (`disable_hold`)

Single press fires on `button_X_press` instead of `button_X_press_release`
only when both features are **off** (both Disable toggles on). That way
hold can be kept (single still fires on release, just without the
250 ms wait) or dropped entirely (single fires on press).

In the table, `on` = feature **enabled**, `off` = feature **disabled**
(i.e. the corresponding Disable toggle is on):

| | Double-tap on, Hold on (= upstream) | Double-tap off, Hold on | Double-tap on, Hold off | Double-tap off, Hold off |
| --- | --- | --- | --- | --- |
| Single press | On release, after a 250 ms wait | On release, immediately (no wait) | On release, after a 250 ms wait | On press, immediately |
| Double press | Separate configurable action | Disabled — a double tap is two single presses (on release) | Separate configurable action | Disabled — a double tap is two single presses (on press) |
| Hold | Configurable action, no single press before it | Still works as upstream (no single press before it) | Disabled — hold actions never run | Disabled — hold actions never run |
| Counter window / 250 ms wait | Active (1 s / 250 ms) | Skipped | Active (1 s / 250 ms) | Skipped |
| Dial rotation | Dims the device selected by the last-pressed button | Triggers once per brightness step (was twice via `dial_rotate_*`); `action_step` exposed, see below | Same | Same |

The counter helper is still a required blueprint input (for compatibility
with the upstream input schema), even though no double-press detection
depends on it when double-tap is off.

### Rotation: step size, floored transition (recommended)

Rotation now triggers on `brightness_step_up` / `brightness_step_down`
(once per dial step, instead of twice via `dial_rotate_*`), and the
blueprint exposes `action_step` — the step size of that rotation
(0–255) — to rotation actions. Fixed step actions (e.g.
`brightness_step_pct: 20, transition: 0.3`) keep working, but they ignore
how far you actually turned.

The recommended rotation setup uses the **full** `action_step` as the
brightness delta (so brightness faithfully tracks total dial distance)
and keeps the transition **floored at 0.3 s**, scaling it with the step
size above that and capping it at 1 s — a constant rate of about
⅔ full-range per second. The floor matters: without it, small steps
would get a near-instant transition and the bulb's discrete commands
would show as visible steps; with it, every step fades for at least
0.3 s, bridging the gap to the next command. Use `action_step` in your
rotation actions, e.g. clockwise:

```yaml
- action: light.turn_on
  target:
    entity_id: light.YOUR_LIGHT
  data:
    brightness: >
      {{ [0, [255, (state_attr('light.YOUR_LIGHT', 'brightness') | int(0)) + action_step] | min] | max }}
    transition: "{{ ([[action_step / 255 * 1.5, 0.3] | max, 1.0] | min) | round(2) }}"
```

and counter-clockwise with `- action_step` instead of `+ action_step`.
A typical step of ~51 then gets 0.3 s (as before), a step of 147 gets
~0.86 s, and 255 is capped at 1 s. Adjust the floor (0.3) and the cap
on transition (1.0) to taste.

## Requirements

- Philips Hue Tap Dial Switch (model `8719514440937/8719514440999`, `RDM002`)
  paired via Zigbee2MQTT
- Home Assistant with MQTT (Zigbee2MQTT publishing to the same broker)

## Import

Click the import badge at the top of this page — it opens the blueprint
import dialog pre-filled in your Home Assistant instance.

Manual import: Settings → Automations & Scenes → Blueprints →
**Import Blueprint**, and paste the raw blueprint URL:

```
https://raw.githubusercontent.com/MoritzTockner/zigbee2mqtt-hue-tap-dial-switch-blueprint/main/zigbee2mqtt-philips-hue-tap-dial-switch-by-smarthomegeeks-io.yaml
```

## Setup

1. Create a **Counter** helper (Settings → Devices & Services → Helpers →
   Add helper → Counter) to count button presses.
2. Create a **Text** (`input_text`) helper to remember the last-pressed
   button. **Each switch needs its own helper.**
3. Create an automation from the blueprint: Settings → Automations & Scenes →
   Create Automation → Create new automation → **Choose blueprint** →
   select *Zigbee2MQTT - Philips Hue Tap Dial Switch by SmartHomeGeeks.io
   (Optional Low-Latency Fork)*.
4. Fill in the MQTT topic of the switch (`zigbee2mqtt/<friendly_name>`),
   the two helpers, and the actions for single press, double press, hold,
   and rotation (clockwise / counter-clockwise) per button.
5. Optionally enable **Disable double-tap (low latency)** if you don't need
   double press — single press then reacts on release without the 250 ms
   wait, and hold still works. Enable **Disable hold** as well if you
   don't need hold either — single press then reacts on press itself.

The dial then adjusts whichever device was last selected with a button
press, exactly as in the upstream blueprint.

## Attribution

Original blueprint by [SmartHomeGeeks.io](https://smarthomegeeks.io/hue-tap-dial-switch/)
(Freddie Leeman), see the
[Community post](https://community.home-assistant.io/t/zigbee2mqtt-philips-hue-tap-dial-switch-by-smarthomegeeks-io/696229).
This fork only adds the optional low-latency input described above; the
`author` field in the YAML retains the original credit.

If you fork this repo further, update the `source_url` field in the YAML
to the raw URL of your copy, so Home Assistant tracks your fork for
updates instead of the upstream forum post.
