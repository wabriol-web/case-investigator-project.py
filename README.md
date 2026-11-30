# CASEFILE//ZERO
CASEFILE // ZERO is a lightweight, command-line Python tracker built to log everyday incidents, link suspects to active cases, and keep records organized with automatic timestamps. Whether tracking a missing wallet, damaged personal items, or smaller day-to-day disputes, it turns scattered notes into a clear, structured log right inside the terminal.

# Features
- Automatically captures and displays the exact date and time (MM/DD/YYYY HH:MM:SS) whenever a new investigation case is created.
- Links suspects directly to existing cases (formatted as Case Name -> Suspect Name) to maintain clear connections between incidents and individuals.
- Prevents duplicate case entries, empty case or suspect names, and registering suspects to non-existent cases.
- Uses nested menu loops (Main Menu and Cases and Suspects submenu) with quick exit (0) controls.
- Allows user to add clues, find multiple patterns in some suspects, and link two cases together.
- Keeps your account safe by adding a log in/sign in feature, and saves your data using JSON files.

# How To Use
1. Run the script in any Python environment (e.g., Programiz).
2. Navigate the Main Menu by typing a number and pressing Enter:
  ~ 1 - Add an investigation case: Enter a unique name for the case (or enter 0 to cancel).
  
  ~ 2 - Manage cases and suspects: Opens a submenu where you can:
  
      1 - View all numbered cases currently logged.
      
      2 - Assign a suspect to an existing case by typing the exact case name followed by the suspect's name.
      
      3 - View the complete list of suspects and their linked cases.
      
      0 - Return to the Main Menu.
  ~ 3 - Credits: View the project creators (Willen Abriol, Xavier Lleva, and Ramon Bulao).
  
  ~ 0 - Exit: Close the application.

# Sample

 |-- CASE INVESTIGATOR PROJECT HOME MENU --|
 (1) Sign in

 (2) Create an account

 (0) Exit

 > 1

 |-- ENTER CREDENTIALS --|

 Username: threenoobs

 Password: password123
 

 Welcome to the Case Investigator Project!
 
 Log Cases, Track Suspects & Clues, Find Connections, and Analyze Patterns.
 
 |-- MAIN MENU --|
 
 (1) Add an investigation case
 
 (2) Manage cases and suspects
 
 (3) Search & find connections

 (4) Case statistics & summary

 (5) Credits
 
 (0) Log out
 
 > 1

 |-- ADD INVESTIGATION CASE --|
 
 Enter new investigation case: (0 to exit) Missing Cheeseburger

 Enter category (e.g., Lost Item, Food Theft, Prank): Food Theft
 
 Case 1 'Missing Cheeseburger' added at 11/29/2026 10:00:16
 
 |-- MAIN MENU --|
 
 (1) Add an investigation case
 
 (2) Manage cases and suspects
 
 (3) Search & find connections

 (4) Case statistics & summary

 (5) Credits
 
 (0) Log out
 
 > 2

 |-- MANAGE CASES --|
 
 (1) Display cases (or filter by Open/Concluded)
 
 (2) Add a suspect to a case
 
 (3) Add a clue / evidence to a case

 (4) Conclude / close a case

 (5) Delete a case
 
 (0) Go back
 
 > 2

 Enter the case ID or name: Missing Cheeseburger
 
 Enter the suspect's name: Willen Bulao

 Suspect 'Willen Bulao' linked to Case #1 'Missing Cheeseburger'.
 
 |-- MANAGE CASES --|

 (1) Display cases (or filter by Open/Concluded)
 
 (2) Add a suspect to a case
 
 (3) Add a clue / evidence to a case

 (4) Conclude / close a case

 (5) Delete a case
 
 (0) Go back

 > 3

 Enter case ID or name: Missing Cheeseburger
 
 Enter clue/evidence: Ketchup stain found near table

 Clue added to Case #1 'Missing Cheeseburger'.

 |-- MANAGE CASES --|

 (1) Display cases (or filter by Open/Concluded)
 
 (2) Add a suspect to a case
 
 (3) Add a clue / evidence to a case

 (4) Conclude / close a case

 (5) Delete a case
 
 (0) Go back

 > 4

Enter case ID or name to conclude: Missing Cheeseburger

Enter final verdict: Willen admitted he ate it by mistake.

Case #1 'Missing Cheeseburger' marked as CONCLUDED at 11/29/26 10:15:42.

|-- MANAGE CASES --|

(1) Display all cases (or filter by Open/Concluded)

(2) Add a suspect to a case

(3) Add a clue / evidence to a case

(4) Conclude / close a case

(5) Delete a case

(0) Go back

> 0

|-- MAIN MENU --|
 
(1) Add an investigation case

(2) Manage cases and suspects

(3) Search & find connections

(4) Case statistics & summary

(5) Credits

(0) Log out

> 3

|-- SEARCH & CONNCECTIONS --|

(1) Search for cases by keyword

(2) Check for repeated suspects or connected cases

(0) Go back

> 2

[CONNECTION ALERT]

-Suspect 'Willen Bulao' appears in 2 cases:

*Case #1: Missing Cheeseburger (concluded)

*Case #2: Missing Fries (open)

|-- SEARCH & CONNCECTIONS --|

(1) Search for cases by keyword

(2) Check for repeated suspects or connected cases

(0) Go back

> 0

|-- MAIN MENU --|
(1) Add an investigation case

(2) Manage cases, suspects & clues

(3) Search & find connections

(4) Case statistics & summary

(5) Credits

(0) Log out

> 4

|-- CASE STATISTICS & SUMMARY --|

Total Cases Logged: 2

Open Cases: 1 | Concluded Cases: 1

Resolution Rate: 50.0%

Most Common Category: Food Theft (2 cases)

Top Repeat Suspect: Willen Bulao (2 cases)

|-- MAIN MENU --|

(1) Add an investigation case

(2) Manage cases, suspects & clues

(3) Search & find connections

(4) Case statistics & summary

(5) Credits

(0) Log out

> 0

|-- CASE INVESTIGATOR PROJECT HOME MENU --|

(1) Sign in

(2) Create an account

(0) Exit

Saving data to cases.json... Done!

Program closed. See you soon!
    

