# CASEFILE//ZERO
CASEFILE // ZERO is a lightweight, command-line Python tracker built to log everyday incidents, link suspects to active cases, and keep records organized with automatic timestamps. Whether tracking a missing wallet, damaged personal items, or smaller day-to-day disputes, it turns scattered notes into a clear, structured log right inside the terminal.

# Features
- Automatically captures and displays the exact date and time (MM/DD/YYYY HH:MM:SS) whenever a new investigation case is created.
- Links suspects directly to existing cases (formatted as Case Name -> Suspect Name) to maintain clear connections between incidents and individuals.
- Prevents duplicate case entries, empty case or suspect names, and registering suspects to non-existent cases.
- Uses nested menu loops (Main Menu and Cases and Suspects submenu) with quick exit (0) controls.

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

 Welcome to the Case Investigator Project!
 
 Add Cases, Suspect People, View Current Investigations, And Make Clarifications.
 
 |-- MAIN MENU --|
 
 (1) Add an investigation case
 
 (2) Manage cases and suspects
 
 (3) Credits
 
 (0) Exit
 
 > 1

 |-- ADD INVESTIGATION CASE --|
 
 Enter new investigation case: (0 to exit) Missing Cheeseburger
 
 Case Missing Cheeseburger added at 11/29/2026 10:00:16
 
 |-- MAIN MENU --|
 
 (1) Add an investigation case
 
 (2) Manage cases and suspects
 
 (3) Credits
 
 (0) Exit
 
 > 2

 |-- CASES AND SUSPECTS --|
 
 (1) Display cases
 
 (2) Add a suspect to a case
 
 (3) Display suspects
 
 (0) Go back
 
 > 2

 Enter the case name: Missing Cheeseburger
 
 Enter the suspect's name: Willen Bulao
 
 |-- CASES AND SUSPECTS --|
 
 (1) Display cases
 
 (2) Add a suspect to a case
 
 (3) Display suspects
 
 (0) Go back
 
 > 3

 1. Missing Cheeseburger -> Willen Bulao
    
 |-- CASES AND SUSPECTS --|
 
 (1) Display cases
 
 (2) Add a suspect to a case
 
 (3) Display suspects
 
 (0) Go back
 
 > 0

 |-- MAIN MENU --|
 
 (1) Add an investigation case
 
 (2) Manage cases and suspects
 
 (3) Credits
 
 (0) Exit
 
 > 0

 Program closed. See you soon!
