# CASEFILE//ZERO
CASEFILE // ZERO is a lightweight, command-line Python tracker built to log everyday incidents, link suspects to active cases, and keep records organized with automatic timestamps. Whether tracking a missing wallet, damaged personal items, or smaller day-to-day disputes, it turns scattered notes into a clear, structured log right inside the terminal.


## Problem Statement
Students frequently misplace personal belongings, lend items, or encounter minor everyday disputes without an organized way to track timelines, witnesses, and clues. CASEFILE // ZERO solves this by providing a structured investigation log that tracks cases from start to resolution and highlights recurring patterns.


## Features
- Automatically captures and displays the exact date and time (MM/DD/YYYY HH:MM:SS) whenever a new investigation case is created.
- Links suspects directly to existing cases (formatted as Case Name -> Suspect Name) to maintain clear connections between incidents and individuals.
- Prevents duplicate case entries, empty case or suspect names, and registering suspects to non-existent cases.
- Uses nested menu loops (Main Menu and Cases and Suspects submenu) with quick exit (0) controls.
- Allows user to add clues, find multiple patterns in some suspects, and link two cases together.
- Keeps your account safe by adding a log in/sign in feature, and saves your data using JSON files.


## Repository Structure
- `docs/` - Project proposal drafts, wireframes, planning documents.
- `src/` - Project source code for CASEFILE // ZERO.
- `data/` - JSON files (`users.json`, `cases.json`) for data storage.

  
# How To Use
1. Run the script in any Python environment (e.g., Programiz).
  
2. **Home Menu:** Choose (1) to sign in, (2) to create an account, or (0) to exit.
   
3. **Main Menu:** Navigate by typing a number and pressing Enter:
   
   (1) `Add an investigation case`: Enter a unique case title and category
   
   (2) `Manage cases and suspects`:Open a submenu to display/filter cases, add suspects, attach clues, conclude a case with a verdict, or delete a case.
   
   (3) `Search & find connections`: Search cases by keyword or scan for repeat suspects or linked cases.
   
   (4) `Case statistics & summary`: View rates, breakdowns, and suspect trends.
   
   (5) `Credits`: View project creators.
   
   (0) `Log out`: Save your data to JSON and return to the Home Menu.

**Sample Program is attached in another file.**

# Wireframe
https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&viewer-ui=modern&target=blank&highlight=0000ff&edit=_blank&layers=1&nav=1&dark=auto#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
## Peer Evaluation
**Willen A. Abriol**: Came up with the case investigator project idea and created the sample program file.

**Xavier Andrew G. Lleva**: Came up with the title, added it's features and description, and created the README.md file

**Ramon Gabriel Sd. Bulao**: Came up with why it would be useful to not only detectives or police officers, but also to normal civilians and students, and created the wireframe.

Overall: We were able to coordinate properly and finish Milestone 1 through teamwork.

Scoring:

Willen- 10/10

Xavier- 10/10

Ramon- 10/10

## Authors

Willen A. Abriol, Ramon Gabriel Sd. Bulao, Xavier Andrew G. Lleva

8 Ilang-Ilang
