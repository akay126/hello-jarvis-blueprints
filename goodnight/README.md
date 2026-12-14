# Goodnight, house

One tap from bed and the house does the rest: lights off, front door locked, shades all the way down, and a soft night light so you can find your way.

## Home Assistant: import the blueprint

[![Open your Home Assistant instance and show the blueprint import dialog with this blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fakay126%2Fhello-jarvis-blueprints%2Fblob%2Fmain%2Fgoodnight%2Fgoodnight.yaml)

Or go to **Settings → Automations & scenes → Blueprints → Import blueprint** and paste:
`https://github.com/akay126/hello-jarvis-blueprints/blob/main/goodnight/goodnight.yaml`

Then create an automation from it and pick:

| Setting | What to choose |
|---|---|
| What starts goodnight | A button by the bed, a double tap on a scene switch, or a helper your voice assistant turns on |
| Lights to turn off | Every room, or an area such as "Downstairs" |
| Locks to lock | Front door, back door |
| Shades or blinds to close | Bedroom and living room shades |
| Night light (optional) | A hallway or bedside lamp, left at about 5% |
| On/off switch (optional) | An `input_boolean` so you can pause it when guests stay over |

## Checklist

- [ ] Every light you want off is in Home Assistant (smart switches or bulbs)
- [ ] The lock reports "locked" in Home Assistant (Z-Wave, Zigbee or Matter locks work best)
- [ ] Shades are motorized and show up as a `cover` entity
- [ ] You have a button or switch within reach of the bed
- [ ] Tested once with someone checking the door is really locked
- [ ] (Optional) an `input_boolean` helper on your dashboard to pause it

## No Home Assistant? Same routine elsewhere

- **Google Home:** Automations → Add → Starter "When I say 'goodnight'" or a scheduled time → Actions: turn off lights, lock door, close blinds.
- **Alexa:** Routines → + → When "Alexa, goodnight" or a smart button press → Add action for each light group, lock and shade.
- **Apple Home:** Automation → "An Accessory is Controlled" (a button) or "A Time of Day" → choose lights off, lock, shades closed.

Locking a door by voice usually asks for a PIN in Google and Alexa, so a button or schedule is smoother.

## Devices that work well

The setup in the reel uses Z-Wave in-wall dimmers, Hue bulbs, a Z-Wave deadbolt and Zigbee motorized blinds. See the full device list with links at [hello-jarvis.com](https://hello-jarvis.com).

---

Want it set up for you? Book a free 30-minute video call at [hello-jarvis.com](https://hello-jarvis.com). Remote help anywhere in the US.
