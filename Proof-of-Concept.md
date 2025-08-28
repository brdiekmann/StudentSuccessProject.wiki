# Features 

## Main:  

* Import the semester schedule (might have to be manual for now, can’t find a downloadable file for it) 

**  Find a way to automate this 

* Add assignments/exams manually or parse syllabi (only the page containing dates) with AI 

**  Use (preferably free) AI API (Gemini for now). Zod validation -> stored in “tasks” after review, can be mannually viewed 

* Automate study blocks and have them be placeable (click & drag, snaps by 15-min increments) anywhere in the schedule for manual tweaks 

**  Add sleep block (minimum hours = 5), only overlap-able item 

* Success score (0-100, Grade scale) 

**  Parameters: task amount, earliness of task start, sleep block distance 

## Side (sorted by desirability): 

* Calendar and heatmap, intensity day varied by task load 

* Pocketbase user syncing  

* Natual-language automated blocking 

**  Gemini prompt example: “study 1hr 30 for calc before quiz” 

**  Gets converted to JSON  

**  Stored into Pocketbase 

 
