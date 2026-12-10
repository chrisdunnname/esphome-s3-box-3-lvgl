# Voice-controlled device pages

Open pages on your Assist display by voice or from Home Assistant. The device's
**Display page** control offers Home, Weather, Lights, Climate, Controls, Covers,
Media, Scenes, Security, and Wi-Fi.

When the display is idle, a page request opens immediately and wakes the screen.
During a voice interaction, the page appears after the response and any follow-up
turns finish. Timers, alarms, and firmware updates take priority.

The latest page request replaces an earlier pending request. Stopping the spoken
response does not cancel the page request. Pending requests are cleared when the
device restarts.

## Before you start

- Your display must have a working Assist satellite and a **Display page** select
  in its Home Assistant device's **Controls** section.
- Assign the satellite/device to the appropriate Home Assistant area.
- The Display page select must belong to the same device as the Assist satellite,
  and its entity ID must end in `_display_page`.
- Each destination area must have exactly one compatible display for the page
  being requested. Other Assist devices without a compatible display can share
  the area.

Displays are discovered automatically. Adding or renaming a satellite does not
require editing a device list in the script.

## Install the Home Assistant script

1. Go to **Settings > Automations & scenes > Scripts > Create script > Create new
   script**. Open its menu and select **Edit in YAML**.
2. Paste the complete [Show device page script](scripts/show-device-page.yaml)
   into the editor and save it. Paste the file as supplied, without adding a
   `script:` heading.
3. Set or confirm its entity ID is **`script.show_device_page`**. The optional
   voice-command automation uses this ID.
4. Run the script, selecting a page and destination area.

The area picker shows areas containing Assist satellites. You can also call the
script from Developer Tools > Actions or another automation:

```yaml
action: script.show_device_page
data:
  page: Weather
  area: your_area_id
```

Replace `your_area_id` with your Home Assistant area ID or its current name.
The destination display must support the selected page.

**Display page** shows the last page requested, rather than the screen currently
visible. After a device restart it resets to Home without opening that page.

## Configure your AI conversation agent

To let an AI assistant open pages when answering questions:

1. Open the saved script's **Settings > Voice assistants** and expose it to
   **Assist**.
2. In your AI conversation agent's options, enable **Device control** under
   **AI tools**.
3. Append the following to the agent's existing instructions. Repeat this for
   each agent used by your displays.

```text
Use the exposed Show device page script to open pages on compatible Assist
displays. Supply the destination Home Assistant area ID or its current name.

Supported pages are: Home, Weather, Lights, Climate, Controls, Covers, Media,
Scenes, Security, and Wi-Fi.

When asked to show or open a supported page, request that page. When answering a
question about local weather, also request Weather while giving the normal
spoken answer. For questions about lights, climate, controls, covers, media,
scenes, security, or device Wi-Fi, request the corresponding page when it would
help show the information being discussed. Leave the page unchanged for
unrelated conversation.

Use the speaking satellite's area unless the user explicitly names another
destination. Do not use the location of a light or other entity being discussed
as the destination screen's area. If the speaking area is unknown, ask which
area's display to use. Do not guess or broadcast.

Call the script while preparing the response. The display will wait until speech
finishes before changing pages. Continue answering the question normally.
Opening a page does not operate its lights, locks, alarm, or other controls.

Check the script's result before confirming the request. Success means the page
was requested; it may appear after speech or an alert finishes. If navigation
fails, explain briefly and continue any answer you can provide.
```

Automatic page changes depend on the AI agent using the script. If your agent
cannot identify the speaking satellite's area, include the destination area in
your request. Phone or text Assist may not have a speaking-device location.

Home Assistant's [script exposure guide](https://www.home-assistant.io/voice_control/exposing_scripts_to_llms/)
provides more information about these settings.

## Optional show/open voice commands

For explicit page commands, create a new automation in **Settings > Automations
& scenes > Automations**. Open **Edit in YAML** and paste the complete
[sentence automation](automations/show-device-page-sentences.yaml).

Enable **Prefer handling commands locally** in your Assist pipeline so these
commands run before the AI agent.

Examples:

- “Show me the weather”
- “Open the lights page”
- “Show the weather in <area name>”
- “Open Wi-Fi in <area name>”

Replace `<area name>` with an actual Home Assistant area name. Without a named
destination, the command uses the speaking satellite's area. If no area is
available, repeat the command with the destination included.

These commands provide a short spoken acknowledgment. Questions handled locally
bypass the AI agent, so its automatic page-change instructions will not apply to
those answers.

See Home Assistant's [custom sentence guide](https://www.home-assistant.io/voice_control/custom_sentences/)
for more information.

## Troubleshooting

- **No compatible display found:** Check the satellite's area, confirm the
  Display page select is on the same device, and check that its entity ID ends
  in `_display_page`. A suffix such as `_display_page_2` will not match.
  Also check that the requested page is available in its dropdown.
- **Multiple displays found:** The destination area contains more than one
  compatible display. Assign displays to distinct areas for individual control.
  The script will not choose a screen automatically, even if only one is online.
- **Display unavailable:** Restore the device's connection to Home Assistant,
  then try again.
- **AI answers without changing the page:** Confirm the script is exposed to
  Assist, Device control is enabled, and the agent instructions are present.
  Try an explicit page command with an area name.
- **The page appears later:** Voice responses and active alerts take priority.
  The page opens when the display is ready.
