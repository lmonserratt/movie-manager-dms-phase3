# 🎬 Movie Manager DMS (Phase 3 – GUI)

**Course:** CEN 3024C – Software Development I  
**Author:** Luis Augusto Monserratt Alvarado  

---

## 💻 Overview

This project is the **Phase 3 implementation** of the *Database Management System (DMS)* assignment.  
It extends the previous CLI version by adding a **fully functional Java Swing GUI**, allowing users to interact with movie data using buttons, menus, and dialogs instead of the command line.

---

## ✨ Features

- **Graphical User Interface (GUI):**
  - Implemented in Java Swing.
  - User-friendly layout with menus, toolbar, and table display.
- **CRUD Operations:**
  - Create: Add new movies manually through a form.
  - Read: Display all movies loaded from a CSV file.
  - Update: Edit any movie’s details through an edit dialog.
  - Delete: Remove a selected movie from the list.
- **Custom Action:**
  - Calculates and displays the **average movie duration**.
- **File Loading:**
  - Load data from an external CSV file or paste lines directly.
- **Data Validation:**
  - Prevents crashes by validating user inputs.
  - Handles invalid file paths or malformed CSV data gracefully.
- **No Database Connection Yet:**
  - Data is stored in memory (Phase 4 will include database integration).

---

## 🧩 How to Build & Run

### 🛠 Build the Project
From the project root folder, run:
```bash
mvn clean package
This generates a runnable .jar file in the target/ directory.

▶️ Run the Application

Run the executable JAR:

java -jar target/movie-manager-dms-1.0.0.jar


The GUI window will open with the following menu options:

File → Load CSV / Paste CSV / Exit

Data → Show All / Add / Edit / Delete

Actions → Average Duration

Help → About

📂 Project Structure

src/
 ├── main/java/dms/
 │    ├── app/Main.java                 ← CLI version (Phase 1/2)
 │    ├── model/Movie.java
 │    ├── service/MovieManager.java
 │    └── gui/                          ← NEW (Phase 3)
 │         ├── GuiMain.java
 │         ├── MovieManagerGUI.java
 │         ├── MovieTableModel.java
 │         ├── MovieFormDialog.java
 │         └── Dialogs.java
 ├── test/java/                         ← Unit tests from Phase 2
 └── resources/
movies_sample.csv
pom.xml

📊 Sample CSV Format

AVA2015,Avatar,James Cameron,2009,162,Science Fiction,8.0
INT2010,Inception,Christopher Nolan,2010,148,Science Fiction,9.0
GOD1972,The Godfather,Francis Ford Coppola,1972,175,Crime,9.2
DKN2008,The Dark Knight,Christopher Nolan,2008,152,Action,9.0
...
The file must contain 7 comma-separated fields:
id,title,director,year,duration,genre,rating

🎥 Demo Video

📹 YouTube Link: (https://youtu.be/ilPQCLqABXU)]
The video demonstrates:

Loading movies from CSV

Displaying all data in the table

Adding, editing, and deleting records

Running the “Average Duration” feature

Data validation and error handling

Program exit confirmation

Your face is visible on screen as required by Canvas

🧾 Notes

Java Version: 17

Build Tool: Maven

GUI Framework: Swing (AWT)

Tested on macOS (IntelliJ IDEA)

📜 License

© 2025 Luis Augusto Monserratt Alvarado
For educational use under Valencia College – Software Development I (CEN 3024C).
