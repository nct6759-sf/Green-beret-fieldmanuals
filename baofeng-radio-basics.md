# Baofeng Handheld Radios — Basic Operation

## The story

In the summer of 1944, three-man teams from the OSS and the British SOE parachuted into occupied France in the dark. They were called Jedburghs — one American or British officer, one French officer, and a radio operator — and their job was to link the French Resistance to London. The radio was the whole mission: without it, the team was just three men in the woods. The operators carried their sets in suitcases, tapped out messages in Morse code on a schedule, and moved every night because German direction-finding teams were hunting their signal. When a Jedburgh team's radio worked, the Resistance got weapons, supplies, and orders. When it didn't, they were on their own. The lesson is the one in this guide: the radio is not an accessory. It is the lifeline — and knowing how to use it, and when not to transmit, is what keeps you alive.

*This guide covers the common Baofeng UV-5R-style handheld radio. Other Baofeng models (UV-82, BF-F8HP, UV-5R Plus) have nearly the same layout and the same buttons, so this guide works for them too.*

![Capt. Aaron Bank (center) with his Jedburgh team near Alès, France, 1944](images/oss-jedburgh-aaron-bank-france-1944.jpg)

*Near Alès, France, 1944 — Capt. Aaron Bank (center) with his Jedburgh team: Henri, the French officer; Jean, the French radio operator; and Michel, guerrilla and driver — beside a Citroën commandeered from a collaborator. Bank later founded the U.S. Army Special Forces. Photo: U.S. Army, public domain (via Wikimedia Commons).*

![Capt. Williams Evans of Jedburgh Team Jude decorated with the Croix de Guerre at Place Bellecour, Lyon, September 5, 1944](images/oss-jedburgh-williams-evans-lyon-1944.jpg)

*Capt. Williams Evans of Jedburgh Team Jude (codename Glamorgan) is decorated with the Croix de Guerre at Place Bellecour, Lyon, September 5, 1944, for his part in the liberation of the city. Photo: CC0 public-domain dedication (via Wikimedia Commons).*

## The legal rule first

**Listening is fine. Transmitting is not always fine.** You can listen to almost any frequency with a Baofeng. But you may only **transmit** on frequencies you are licensed or authorized to use:

- **FRS (Family Radio Service)** — the license-free walkie-talkie channels. A Baofeng is technically not type-approved for FRS, but these are the channels most people mean when they say "license-free." Know the rules before you transmit.
- **GMRS (General Mobile Radio Service)** — requires an FCC license. No test, just a fee and a form, and it covers your whole family.
- **Amateur radio (ham)** — requires passing a license test (Technician level is the entry one). This is the most flexible option and what most radio users go for.
- **MURS, business, and emergency frequencies** — only if you are authorized for them.

**Bottom line:** program the radio, listen all you want, and do not press the transmit button until you know you are allowed on that frequency. In a genuine life-or-death emergency, any frequency may be used to call for help.

## The radio's parts

Hold the radio with the screen facing you.

- **Antenna** — screws onto the top. Always have it attached before transmitting. Transmitting without an antenna can damage the radio.
- **Power/volume knob** — on top, next to the antenna. Turn it clockwise to turn the radio on and turn the volume up.
- **PTT (Push-To-Talk) button** — the big button on the left side. Hold it down to talk, release it to listen. Never hold it down when you are not talking.
- **CALL button** — below the PTT on the left side. On most models it sends a call tone or turns on the flashlight (depends on model — check yours).
- **MONI button** — below the CALL button. Hold it to temporarily open the squelch and hear weak signals.
- **Keypad** — the numbered buttons on the front, plus MENU, up/down arrows, and EXIT.
- **Screen** — shows the frequency, channel, and battery level. Two lines: the top line is the main frequency, the bottom line is the second one.
- **Battery** — slides onto the back. The charging cradle plugs into the wall.

## Charging

**Why you charge before you use it:** a Baofeng battery lasts roughly 8–12 hours on standby and much less if you transmit a lot. A dead radio in the field is just a paperweight.

1. Slide the battery onto the back of the radio until it clicks.
2. Place the radio in the charging cradle. The light turns red while charging and green when full.
3. A full charge takes about 3–4 hours from empty. Do not leave it on the charger for days — it shortens battery life.
4. Carry a spare battery if you have one. In the field, a spare battery is worth more than almost any accessory.

## Turning it on and setting volume

1. Turn the power/volume knob clockwise until you hear a click and the screen lights up. The radio will announce its startup.
2. Keep turning clockwise to raise the volume. Turn it until you can hear the static or a signal clearly, but not so loud it hurts.
3. To turn it off, turn the knob counter-clockwise until it clicks.

## Squelch — the static killer

**Why squelch matters:** without squelch, the radio hisses static all the time. Squelch is a gate — it only lets sound through when a real signal is strong enough. Too low and you hear static; too high and you miss weak signals.

1. Press **MENU**, then press **0** (SQL). The screen shows a number, usually 0–9.
2. Use the up/down arrows to set it. **Start at 1 or 2.** That is sensitive enough to hear most signals but quiet enough to kill the static.
3. Press **MENU** again to save, then **EXIT**.
4. If you hear constant static, raise it one number. If you are missing calls, lower it one number.

## Two modes: VFO and channel mode

**Why there are two modes:** VFO mode is for typing in a frequency directly — like tuning a radio by hand. Channel mode is for using frequencies you have already saved — like presets on a car radio. You will use channel mode most of the time once your channels are saved.

- **VFO mode (frequency mode):** the screen shows a raw frequency like `146.520`. You type in any frequency with the keypad.
- **Channel mode:** the screen shows a channel number like `CH-001` and the saved frequency.

**To switch between them:** press the **VFO/MR** button (top right of the keypad). Each press toggles between the two modes.

## Entering a frequency (VFO mode)

1. Press **VFO/MR** until you are in VFO mode (the screen shows a frequency, not a channel number).
2. Use the arrow keys or the **BAND** button to pick the right band — VHF (136–174 MHz) or UHF (400–520 MHz). Most local simplex and repeater use is on 2 meters (144–148 MHz, VHF) or 70 cm (420–450 MHz, UHF).
3. Type the frequency on the keypad. For 146.520, press `1 4 6 5 2 0`. The radio fills in the rest.
4. You are now listening on that frequency. If someone transmits on it, you will hear them.

## Saving a channel

**Why save channels:** typing a frequency every time is slow and error-prone. Save the frequencies you use into channels once, and then you just turn the knob.

1. Go to VFO mode and enter the frequency you want to save.
2. Press **MENU**, then press **27** (MEM-CH). The screen shows a channel number.
3. Use the up/down arrows to pick an empty channel number.
4. Press **MENU** to save, then **EXIT**.
5. Press **VFO/MR** to switch to channel mode. Use the up/down arrows to scroll to your saved channel.

To **delete** a channel: MENU, then **28** (DEL-CH), pick the channel, MENU to confirm, EXIT.

## Transmitting and receiving

1. **Listen first.** Before you transmit, listen for a few seconds. If someone is already talking, wait.
2. **Hold the radio about 2 inches from your mouth**, antenna pointing up and away from your head.
3. **Press and hold the PTT button.** Wait a half-second before you start talking — the first part of your words gets cut off if you talk immediately.
4. **Talk clearly and slowly.** Say who you are calling, then who you are: "Base, this is Noah." Keep it short.
5. **Release the PTT when you are done.** Say "over" so the other person knows you are done talking.
6. **To answer**, wait for them to finish, then press PTT and reply.

**Simple etiquette:**
- Keep transmissions short — under 30 seconds when you can.
- Don't step on other people. If two people talk at once, nobody hears either.
- Use plain language. No codes unless your group has agreed on them.
- Identify yourself. On ham radio this is required by law; on any radio it is just good practice.

## The A/B button and dual watch

The radio has two frequency lines on the screen (A on top, B on bottom). The **A/B button** switches which one is active for transmitting. The radio listens to both at once — this is called dual watch. If you only use one frequency, ignore the second line, or set both lines to the same frequency so you don't get confused.

## Quick troubleshooting

- **Radio won't turn on:** battery not seated, or battery dead. Re-seat it and charge it.
- **You can hear but nobody hears you:** check you are on the right frequency, antenna is attached, and you are actually pressing PTT fully. Also check you haven't accidentally set a transmit tone (CTCSS) that the other radio doesn't expect.
- **Constant static:** squelch is too low. Raise it (MENU, 0, up arrow).
- **Screen shows a frequency but no sound:** volume is down, or you are on the wrong line (A vs B). Press A/B to switch lines.
- **Can't enter a frequency:** you are in channel mode. Press VFO/MR to switch to VFO mode.

## What to program first

A good starter set of channels to save:

1. Your group's agreed simplex frequency (a frequency your group uses to talk directly, radio to radio).
2. Your local NOAA weather frequency (162.400–162.550 MHz — listen only).
3. Your local ham repeater, if you are licensed.
4. Any local emergency or community frequencies your group uses.

Write your channel list on a card and keep it with the radio. If the radio resets, you will be glad you did.
