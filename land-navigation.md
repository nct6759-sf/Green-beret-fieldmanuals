# Basic Land Navigation with Topographic Maps

## The story

In 1846, the Donner Party left Missouri for California, following a guidebook by a man named Lansford Hastings that promised a shortcut through the mountains. The shortcut — the Hastings Cutoff — did not exist as Hastings described it. The party spent weeks hacking through the Wasatch Mountains and crossing the Great Salt Lake Desert, losing time they could not afford. By the time they reached the Sierra Nevada, winter had arrived, and they were trapped. Of the 87 people who set out, 48 survived. The Donner Party is the classic American lesson in land navigation: a bad map and a wrong route can kill you just as surely as a bullet.

*Land navigation means knowing where you are, knowing where you want to go, and getting there on foot using a map and a compass. No phone, no GPS — just paper, a needle, and your brain. This guide assumes you have never held a topo map before.*

## Reading a topo map

**Why a topo map is different from a road map:** a road map shows you roads and towns. A topo map shows you the shape of the ground itself — hills, valleys, cliffs, and streams — so you can plan a route that is actually walkable, not just a straight line through a cliff.

### Contour lines — the most important thing on the map

**Why contour lines matter:** they are the only way a flat piece of paper can show you a three-dimensional hill. Once you can read them, you can "see" the terrain without being there.

- A **contour line** connects all points at the same height above sea level. If you walked along a contour line, you would stay at exactly the same elevation the whole way.
- **Contour interval** is the height difference between one contour line and the next. It is printed in the map's margin (for example, 10 meters or 40 feet). If the interval is 10 meters, each line is 10 meters higher than the one below it.
- **Lines close together = steep ground.** The closer the lines, the steeper the slope.
- **Lines far apart = flat or gentle ground.**
- **Concentric circles = a hilltop.** The innermost circle is the highest point.
- **A V shape pointing uphill = a valley or a draw** (a small valley). The point of the V aims toward higher ground.
- **A V shape pointing downhill = a ridge or a spur.** The point of the V aims toward lower ground.
- **A U shape = a re-entrant** (a small dip in a hillside) or a saddle between two hills, depending on context.

**Practice:** look at a topo map of a place you know. Find a hill you have walked up. Count the contour lines from the bottom to the top and multiply by the contour interval — that is the hill's height. Then look at how close together the lines are and match that to how steep the hill felt.

### Scale

**Why scale matters:** scale tells you how far a distance on the map is in the real world. Without it, the map is just a picture.

- Scale is printed in the margin, for example **1:24,000** (a common USGS topo map scale). This means 1 inch on the map equals 24,000 inches on the ground — about 2,000 feet, or roughly 0.38 miles.
- There is also a **bar scale** printed on the map — a little ruler you can use to measure distances directly. Use it: hold a piece of string along your route on the map, then measure the string against the bar scale.
- **Rule of thumb:** on a 1:24,000 map, 1 inch is about 2,000 feet. On a 1:50,000 map (common military scale), 1 inch is about 0.8 miles and 1 centimeter is 500 meters.

### The grid

**Why the grid matters:** the grid is how you describe a location precisely enough for someone else to find it. "By the big oak tree" is not a location. A grid coordinate is.

- Topo maps have a **grid** of lines running north-south and east-west. On military maps, the grid squares are 1 kilometer on a side.
- A **grid coordinate** is read "right, then up" — first the easting (how far right), then the northing (how far up). For example, a 6-digit grid coordinate like `123456` means easting 123, northing 456.
- The more digits you add, the more precise the location. A 6-digit coordinate gets you within 100 meters. An 8-digit coordinate gets you within 10 meters.

### The legend and the margin

- The **legend** explains every symbol on the map: roads, trails, buildings, water, vegetation, boundaries. Read it before you use the map — a symbol you don't understand is a symbol that can mislead you.
- The **margin** has the map's name, scale, contour interval, date, and the **declination diagram** (see below).

### Terrain features

Learn to recognize these five major terrain features on a map — they are the landmarks of land navigation:

1. **Hill** — concentric contour lines, high ground.
2. **Ridge** — a long raised line of ground, contour lines in a U or V shape pointing downhill.
3. **Valley** — a low area between hills, contour lines in a V shape pointing uphill.
4. **Saddle** — a low point between two hills, where the contour lines look like an hourglass.
5. **Depression** — a low spot with no outlet, shown by contour lines with small tick marks (hachures) pointing inward.

## The compass and how to use it

### Parts of a compass

- **Baseplate** — the clear plastic plate. You lay it on the map.
- **Direction-of-travel arrow** — printed on the baseplate. This is the direction you want to go.
- **Rotating bezel (housing)** — the ring with degree numbers around it. You turn it to set your azimuth.
- **Magnetic needle** — the red-and-white needle inside the housing. The red end points to magnetic north.
- **Orienting arrow** — printed on the bottom of the housing. You line the needle up with this arrow.

### How to hold a compass

Hold it flat in your hand, at about waist height, away from metal objects (your rifle, a belt buckle, a vehicle, power lines — all of these can pull the needle off). Keep it level. If the needle is tilted, it will drag and give you a wrong reading.

## Magnetic declination and the declination diagram

**Why declination matters:** your compass needle points to magnetic north, but your map is drawn to grid north (and true north is a third thing). These three norths are not in the same place, and if you don't correct for the difference, you will walk off course — sometimes by a lot.

- **True north** — the North Pole. The top of the map.
- **Grid north** — the direction of the grid lines on the map. Very close to true north, but not exactly.
- **Magnetic north** — where your compass needle points. This is in northern Canada, not at the North Pole, and it moves slowly over time.

**The declination diagram** is printed in the map's margin. It shows the angles between the three norths at the time the map was made. The angle between grid north and magnetic north is called the **G-M angle** (grid-to-magnetic angle).

**How to convert:**

- **From map (grid) to compass (magnetic):** if the G-M angle says magnetic north is to the *east* of grid north, you *add* the G-M angle to your grid azimuth to get your magnetic azimuth. If magnetic north is to the *west*, you *subtract* it.
- **From compass (magnetic) to map (grid):** do the opposite — subtract if magnetic is east, add if magnetic is west.
- **A simple memory aid:** "East is least, west is best" — when going from magnetic to grid, subtract if the declination is east, add if it is west. When going from grid to magnetic, do the reverse.

**In Texas:** the declination is roughly 4 degrees east (magnetic north is east of grid north), but it changes slowly over time and varies by location. Always check the declination diagram on your specific map.

**Why this matters in practice:** a 4-degree error doesn't sound like much, but over 1 kilometer it puts you about 70 meters off course. Over 5 kilometers, that's 350 meters — enough to miss a checkpoint or a road entirely.

## Taking and following an azimuth

**Why an azimuth:** an azimuth is a direction expressed as a number of degrees from north, clockwise. North is 0 (or 360), east is 90, south is 180, west is 270. An azimuth lets you walk in an exact direction, even when you can't see your destination.

### Taking an azimuth from the map

1. Lay the map flat. Place your compass on the map with the edge of the baseplate connecting your starting point and your destination.
2. Turn the bezel until the orienting lines on the bottom of the housing are parallel with the north-south grid lines on the map, with the orienting arrow pointing to the top of the map (north).
3. Read the number on the bezel at the direction-of-travel arrow. That is your **grid azimuth**.
4. Convert it to a **magnetic azimuth** using the G-M angle (see above).

### Following an azimuth in the field

1. Hold the compass flat in front of you.
2. Turn the bezel to your magnetic azimuth.
3. Turn your whole body until the red end of the needle lines up with the orienting arrow (the needle is "in the shed" — inside the arrow outline).
4. Look up and pick a landmark in the direction the direction-of-travel arrow is pointing — a tree, a rock, a fence post.
5. Walk to that landmark. When you get there, take the azimuth again and pick a new landmark. Repeat.
6. **Why pick a landmark instead of staring at the compass:** staring at the compass while you walk means you are not watching where you are going. You will trip, walk into a fence, or walk off a cliff. Pick a landmark, walk to it, repeat.

## Plotting your position

**Why you need to know where you are:** if you don't know where you are, you can't plan a route to anywhere else. Plotting your position is the first step in every navigation task.

- **By terrain association:** look around, find features you can see (a hill, a road, a stream), find those same features on the map, and figure out where you must be standing to see them that way. This is the simplest method and the one you will use most.
- **By grid coordinate:** use the grid lines to read your position off the map (see the grid section above).

## Resection — finding where you are from two known landmarks

**Why resection matters:** sometimes you know where two things are on the map, but you don't know where *you* are. Resection uses those two known points to find your position. It is one of the most useful navigation skills there is.

1. **Identify two landmarks you can see** — a hilltop, a water tower, a road intersection — and find both on the map.
2. **Take an azimuth to the first landmark.** Point your compass at it and read the magnetic azimuth. Convert it to a grid azimuth.
3. **Plot a back azimuth on the map.** The back azimuth is the opposite direction — add or subtract 180 degrees. Draw a line from the landmark on the map in the direction of the back azimuth. You are somewhere on that line.
4. **Repeat for the second landmark.** Draw a second line from the second landmark.
5. **Where the two lines cross is your position.** The lines should cross at a good angle (ideally close to 90 degrees). If they cross at a very shallow angle, your position is less accurate — pick landmarks that are spread apart.

## Intersection — finding where a distant point is from two positions

**Why intersection matters:** it is the reverse of resection. You want to know where something is — an enemy position, a water source, a landmark — but you can't get to it. Intersection lets you find it on the map from two different spots.

1. Go to a known position (Position A). Take an azimuth to the distant point and plot it on the map as a line from Position A.
2. Move to a second known position (Position B), some distance away. Take another azimuth to the same distant point and plot a second line from Position B.
3. Where the two lines cross is the location of the distant point.

## Pace count

**Why pace count matters:** when you can't see landmarks, you need to know how far you have walked. Pace count is how you measure distance on foot.

- A **pace** is two steps (left foot, then right foot — that is one pace).
- **Find your pace count:** walk 100 meters on flat ground and count your paces. Most people take 60–70 paces per 100 meters. Do this several times and take the average.
- **Your pace count changes with terrain.** Uphill, in sand, in mud, or at night, your pace count goes up (shorter steps). Downhill, it goes down. Adjust your estimate.
- **Use pace count with your azimuth:** walk your azimuth, count your paces, and when you have gone the distance you planned, stop and re-check your position. This is called dead reckoning.
- **Use pace beads or tally marks** to keep count — it is easy to lose track after a few hundred paces. A simple method: move one bead for every 100 meters.

## A simple practice exercise

**Why practice matters:** navigation is a skill, and skills only work if you have done them before. This exercise takes an hour and teaches you the basics.

1. Get a topo map of a local park or area you know, and a compass.
2. Pick a starting point and a destination about 1 kilometer away, in terrain you can walk.
3. Plot the route on the map. Take the azimuth. Convert for declination. Write it down.
4. Walk the azimuth using the landmark method. Count your paces.
5. When you think you have arrived, stop. Use resection or terrain association to check your position on the map.
6. How close were you? If you were off, figure out why — was it the declination, the pace count, or did you drift off the azimuth?
7. Do it again, from a different starting point. Each time, you will get more accurate.

**Practice at night too.** Night navigation is a different skill — your pace count changes, landmarks are harder to see, and it is easy to get disoriented. Practice it in a safe area before you need it.
