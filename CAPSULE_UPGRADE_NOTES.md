# Media Universe Capsule Upgrade

This version applies the final conversation direction to the Lovable React project.

## Core change
The item page is now Capsule-first:

Library -> tap cover -> read-only Media Capsule -> choose React / Review / Play / Collect / Records / Rate -> Edit hidden behind button.

It no longer opens the React/tools tab first.

## Main improvements
- Added a read-only Media Capsule with cover, title, status seal, rating, large fancy quote, summary, generated review brief, stamps, highlight, and recent records.
- Hid Edit / Manage behind the pencil/button.
- Added a generated review brief utility so the Review Machine can build a brief from chips.
- Changed Quick React into a 3-step mobile flow: Mood -> Stamps -> Heart.
- Reworked Play so the main experience is one adaptive 5-card deck session, with extra toys tucked away.
- Reworked Collect into Quotes / Scenes / Characters / Stamps instead of scattered tools.
- Made quote cards larger and more decorative.
- Added Surprise Me to the library.
- Added status wax-seal badges on covers.
- Expanded balanced reactions, including negative/mixed reactions.
- Pushed the dark style closer to Midnight Atelier.

## Important note
I checked syntax by transpiling the changed TS/TSX files with TypeScript. I could not run a full Vite build because dependencies are not installed in this environment and npm install timed out. The source is structured for the original Lovable/TanStack project.
