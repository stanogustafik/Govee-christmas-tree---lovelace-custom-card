**English** | [Slovensky](README.sk.md)

# Govee Tree Card

A Lovelace card for Home Assistant that controls lighting effects of a Govee Christmas tree / string light. It works with the `light` entity from the **govee2mqtt** integration (effects = Govee scenes). It has a live tree preview, colour swatches, brightness, big favourite-effect buttons and a visual editor.

Plain vanilla JS, no build step. Effect buttons pulse while a change is pending (MQTT can take several seconds) and show a check mark once the effect is active.

## Installation

### HACS (custom repository)

1. In HACS open the menu (⋮) → **Custom repositories**.
2. Add `https://github.com/stanogustafik/Govee-christmas-tree---lovelace-custom-card` as type **Dashboard** (older versions: *Lovelace*).
3. Find **Govee Tree Card** and press **Download**.
4. Hard-refresh the browser (Ctrl+F5). HACS adds the resource automatically; if not, add it manually (below).

### Manual

1. Copy `govee-tree-card.js` to `/config/www/`.
2. Go to **Settings → Dashboards → ⋮ → Resources** and add `/local/govee-tree-card.js` as a **JavaScript module**.
3. Hard-refresh the browser.

The card then appears in the **Add card** picker as "Govee Tree Card". If it does not, check the browser console (F12) for `GOVEE-TREE-CARD v1.3.0`; if missing, the resource is not loaded or is cached.

## Configuration

```yaml
type: custom:govee-tree-card
entity: light.christmas_tree_lights
segment_prefix: light.christmas_tree_lights_segment_   # ..._segment_001 .. _010
segment_count: 10
layout: auto                      # auto | horizontal | vertical
speed_entity: number.my_speed     # optional
favorites_entity: input_text.tree_favorites   # optional
allow_edit: true
effects: [Christmas Eve, Twinkle] # optional: limit the effect list
favorites:
  - effect: Christmas Eve
    icon: "🎅"
    name: Christmas
  - Twinkle
```

| Option | Default | Description |
|---|---|---|
| `entity` | required | Main govee2mqtt light. Its `effect_list` attribute provides the effects. |
| `segment_prefix` | `light.christmas_tree_lights_segment_` | Prefix of segment entities; `001`… is appended. |
| `segment_count` | `10` | Number of segments; `0` disables them. |
| `layout` | `auto` | `horizontal` = 16:9 tile, `vertical`, or `auto` (switches at ~600 px). |
| `effects` | all | Limit the displayed effects. Do not set it to an empty list. |
| `favorites` | built-in set | Favourite buttons: an effect name or `{effect, icon, name}`. |
| `favorites_entity` | – | `input_text` helper that stores favourites edited in the card, shared across devices. |
| `allow_edit` | `true` | Shows the pencil button for editing favourites. |
| `speed_entity` | – | Optional `number` entity written via `number.set_value`. |

### Editing favourites

Press the pencil, then **+** or an existing button. Type part of an effect name (case and accents ignored) and pick it from the filtered list, then optionally set an emoji and label. Saved favourites are stored in `favorites_entity` if set, otherwise in the browser's local storage. Create the helper under **Settings → Devices & services → Helpers → Text** with **maximum length 255**.

## Limitations

- Govee's API does not expose the speed of built-in effects, so the speed slider only changes the preview animation unless you set `speed_entity`.
- The preview is an estimate derived from the effect name; real colours and motion come from Govee.
- Segment entities can be `unknown`/`unavailable` until set or reported by govee2mqtt.

## Troubleshooting

If the effect list is empty, check in **Developer tools → States** that `entity` has an `effect_list` attribute, and remove any `effects: []` from the card config.

## License

MIT
