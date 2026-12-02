# Claude Prompt

Put photos of your two sketches in the `sketches` folder first. Then copy everything below the line into the Claude Code panel in VS Code and fill in every [bracket]. Type `@` to point Claude to a file.

---

I'm an interaction design student.

Attached are photos of my hand-drawn sketches of a homepage and detail page for a website that archives all 41 observations of play at Northeastern University. Please build it as a working web page and keep all the code in one HTML page.

**The Data**
Use the Play Time data already in this project. Use only this data. Don't invent entries, fields, or details. All 41 entries must appear.

**My Sketches: Homepage**
I organized the homepage primarily by Location (a map), combined with Category (what pulled people in, shown by color).

Homepage, top to bottom:

- A simple header: the title "Play in the Gaps" on the left, and links "Map · List · About" on the right. "List" scrolls to the list section. "About" opens a short about section with a placeholder I'll fill in.
- My definition, large, in IBM Plex Serif.
One line under it: "Curiosity → The gap → Own rules → Play"
- The map (details below).
- The key, right under the map.
- A list of all 41 entries, grouped under "Campus," "Home," and "Off campus." Each row shows the color dot, the activity name, and the place, and opens that entry's detail page.

Theme: "field notes." It should feel like a calm notebook: off-white paper background, thin light-gray pencil-like lines for the map, and color only where play happened.

- The homepage is a simple, hand-drawn-feeling map of Northeastern's campus (see @sketches). Draw it with simple outlines in light gray, not a real map image. Label the places that show up in the data, like Snell Library, Centennial Common, Krentzman Quad, Curry Student Center, Marino, West Village, Ryder Hall, Ruggles, and Huntington Avenue.
- Each entry is a colored dot placed at its location. If several entries share a place, cluster their dots there without overlapping.
- Entries at someone's home or apartment go in a strip along the bottom labeled "Home."
- Entries far from campus (like Mt. Pemigewasset, NYC, Needham, Great Blue Hill, Boston College, Chinatown, Wegmans) sit along the edges of the map with a small arrow pointing off the map and the place name, like "Mt. Pemigewasset, NH ↑."
- If a location in the data is unclear, place it in the closest group and tell me what you assumed.
- Please include my definition at the top: "Play at Northeastern happens in the gaps: when ordinary moments or spaces let us shift their purposes under rules we make ourselves, often sparked by curiosity and sustained by choice."
- Colors (based on the "pulled or pushed the player in" column):
    - Purple #6B3FA0 = Curiosity
    - Green #2E7D4F = Instant gratification
    - Orange #D9541E = Challenge
    - Gray #8A8A8A = Other pulls (Visibility, Urgency, Community, Earned gratification, or blank)
    - Everything else stays black (#101010), off-white (#F9F9F9), and light gray.

- Typeface: IBM Plex from Google Fonts. IBM Plex Serif for the definition and headings, IBM Plex Sans for body text, IBM Plex Mono for data labels like dates, times, and place names.
- Size or position means: position = where it happened. All dots are the same size.
- Put a key (legend) right below the map with the four colors and labels. Each dot also shows a short label (the activity name) so color isn't the only clue.
- What you can tap/click:
    - Each dot opens that entry's detail page.
    - Tapping a color in the key highlights only those entries and fades the rest. Tapping it again shows all entries.

My Sketches: Detail page

When someone clicks an entry, show a detail page with:
- The activity name, the photo, date, time, location, and the short description.
- A row of four boxes with arrows between them, matching my framework sketch: Curiosity → The gap → Own rules → Play. Fill them from the data only:
    - Curiosity: what pulled them in, plus the "why" explanation for it
    - The gap: when and where it happened
    - Own rules: the "in what ways was it playful" answer, plus its "why" explanation
    - Play: the feeling they picked, plus its "why" explanation
- The box for the pull uses that entry's color.
- At the bottom: "More entries with the same pull," showing 3 other entries of the same color that link to their pages.
- A clear "Back to the map" link at the top.


**Design**
Don't design it for me.
Match the layout of my sketches as closely as you can.
Default colors to black, white, and gray unless I indicate otherwise.
Make it mobile friendly: the layout should work on a phone screen, with text readable without zooming and tap targets big enough for a finger.
Don't add hover effects or tooltips. Everything should work by tapping or clicking, and nothing should be hidden behind a hover.
Follow usability and accessibility best practices.
If something in my sketches is unclear, tell me what you assumed instead of guessing silently.
