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
Attached file.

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
