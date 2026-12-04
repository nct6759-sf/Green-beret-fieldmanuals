# The Jungle Antenna — Field-Expedient Quarter-Wave Ground Plane

## The story

During the Vietnam War, small MACV-SOG reconnaissance teams operated deep in Laos and Cambodia, far beyond friendly lines. Their only link to the outside world was a radio — and in the jungle, a standard whip antenna often could not reach base. The teams carried wire and built field-expedient antennas, throwing them up into the trees to get the range they needed to call for extraction or air support. In many cases, that improvised antenna was the difference between getting out and not coming home. The jungle antenna in this guide comes from that tradition — it was formalized in training material at Fort Bragg, but it was proven in the jungle, by men whose lives depended on it.

*Source: U.S. Army, Company B, 3rd Battalion, 7th Special Forces Group (Airborne) — Jungle Antenna Construction Guide (improvised 292-type antenna). Used with FM radios, can increase quality and range up to ~30 km in the field.*

## What it is

A jungle antenna is a field-expedient antenna built from wire, sticks, and whatever non-conductive bits you have on hand. It has four wires:

- **One radiator** — sticks straight up and does the talking.
- **Three ground-plane legs** — angle down and out like the legs of a tripod. They give the signal something to push against, which makes it radiate outward in every direction instead of straight up.

It was built for jungle work because you can throw it up in a tree with wire and sticks and get real range out of a manpack FM radio.

![Diagram of the finished jungle antenna: one vertical radiator, three ground legs at about 45 degrees, a stick triangle, and plastic-spoon insulators, hung from a tree branch by 550 cord](images/jungle-antenna-diagram.png)

*What you're building — one radiator up, three ground legs down and out, held apart by a stick triangle, with insulators (plastic spoons work) at the corners. Length of each wire = 234 ÷ MHz (feet). Diagram drawn for this guide.*

## Why this design works

**Why a wire antenna beats the whip antenna on your radio:** a radio's short whip antenna is a compromise — it is built to be small, not to reach far. This antenna is cut to exactly the right length for the frequency you are using (one quarter of the wavelength), so it radiates your signal efficiently instead of wasting it as heat. The three ground legs give the signal something to push against, which sends it outward in every direction instead of straight up into the sky. And because you hang it high in a tree, it clears the jungle canopy that would otherwise swallow your signal. Height and the right length are the whole trick — that is why a few feet of wire can reach 30 km when a whip antenna cannot reach 3 km.

## The one formula

Each of the four wires is **one quarter of a wavelength**. The formula:

```
Length of one wire (feet) = 234 / frequency (MHz)
```

- Example: operating on **40 MHz** → 234 / 40 = **5.85 feet** (about 5 ft 10 in) per wire.
- The antenna works fine if you are within **±15%** of the right length — don't stress about being exact to the inch.
- The same formula scales to any frequency. For a LoRa board at 915 MHz, each leg is about **3 inches**.

## Materials

- **Wire** — WD-1 field wire is what the guide calls for. Any copper wire works: lamp cord, 14-gauge THHN, stripped extension cord. You need four lengths, each one your quarter-wave length **plus 6 inches on each end** for tying and stripping. At 40 MHz that's about **27.5 feet total**.
- **Three spacing sticks** — each one as long as your wire elements, about finger-thick, lightweight wood.
- **Five insulators** — anything non-conductive: plastic spoons, bottle necks, buttons, plastic bags, cut PVC pipe, zip ties.
- **550 cord or rope** — for hanging the antenna.
- **Tape, wire, or cordage** — for tying things off.

## Tools

Measuring tape, wire snips, wire strippers. (In a pinch: a knife and your teeth — strip carefully.)

## Build steps

1. **Cut the four wires.** Each one is your quarter-wave length plus 6 inches on each end. Strip about 6 inches of insulation off **both** ends of every wire.
2. **Tie the three sticks into a triangle.** This is the frame that holds the three ground legs apart at the right angle.
3. **Tie one insulator to each corner of the triangle.**
4. **Attach the three ground-plane wires** — one to each insulator on the triangle, stripped end toward the center. Bring the other ends of all three together at the top and **twist them together**. That twisted bundle is your ground connection.
5. **The fourth wire is the radiator.** It connects to the center of the radio's antenna connection. The three twisted-together ground wires connect to the outer ground side (the shell of the connector).
6. **Hang it.** Tie 550 cord to the top and throw it over a high branch, or lash it to a pole. Get it as high as you can and clear of other branches and metal. The radiator points up; the three legs angle down and out at roughly 45 degrees, held apart by the stick triangle.

## Two things that make or break it

1. **The radiator must only touch its insulator and the radio connection.** If it touches a wet branch or a metal pole, it shorts to ground and you get nothing.
2. **Keep the wire tight but not stretched.** Trees sway — if you tie it off solid, it will snap. Leave a bit of slack on one end, or run it through a pulley or an old inner tube so it gives.

## Tuning and troubleshooting

- **Weak signal?** Adjust the height first, then the wire length. Higher and clearer beats longer almost every time.
- **No signal at all?** Check that the radiator isn't touching anything conductive, and check your connections at the radio end.
- **Wind?** Support the antenna from a tree trunk or a strong branch, and use the slack/pulley trick above so swaying trees don't break the wire.

## Safety and legal note

Only transmit on frequencies you are licensed or authorized to use. Building the antenna is legal; transmitting on military, emergency, or licensed bands without authorization is not.
