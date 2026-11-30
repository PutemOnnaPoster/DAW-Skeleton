# DAW-Skeleton
This contains my final project; a digital audio workstation that displays notes and allows the user to create drum patterns.
- The Problem:
The issue was that digital audio workstations lack efficient chopping, time stretching, and transposition. I find myself cycling through multiple softwares to accomplish what I want. This project is an attempt to consolidate those important features in the name of convenience.
- How it Works:
The project is a step sequencer implementing a timer, boolean logic, a graphical interface, and audio files that allow the user to place notes for three tracks kick, snare, and hi-hat. The interface consists of 32 clickable nodes for each of the three tracks with a pause/play button, a restart button, and a tempo field. It is coded in java and has an audio engine, timing clock, playback logic, and looping behind the scenes that make it function.
The tools used are java, javaFX, objects, git, GitHub.
This is a functional Daw with minimal features.
- Roadmap:
- [x] Import java.io.file, java.io.IOException, and javax.sound.sampled.* in AudioEngine class
- [x] Create Audio Engine methods and constructor
- [x] Load clap file
- [x] Import AudioEngine into Pattern class
- [x] Create Pattern methods and constructor
- [x] Initialze active steps of array
- [x] Create Graphic user interface with screen class
- [x] Put nodes in for each track of the DAW
- [x] Put the play button and reset button in
- [x] Add multiple tracks and revamp the button creator with for loops, patterns and their methods to make a row for each sound
- [x] Put the bpm field in and rework the timer method to adjust to the new bpm
- [x] Save kick and hi-hat sounds to samples folder
- [x] Create Files, Audio Engines, Patterns, a pattern array and The Screen in main to launch the program
- Instructions:
1. Open terminal and clone repository with git clone https://github.com/PutemOnnaPoster/DAW-Skeleton.git
2. Launch IntelliJ Idea click open, locate the repository, and open it
3. Install JavaFX SDK 27.0.1 from https://gluonhq.com/products/javafx/
4. Extract it to a folder like C:\JavaFX\javafx-sdk-27.0.1
5. Open File, project strucure, and libraries
6. Add C:\JavaFX\javafx-sdk-27.0.1 as a library and apply changes
- To configure VM options:
7. open the drop down next to the run button while on the screen class
8. Select Edit Configurations
9. Add --module-path "C:\JavaFX\javafx-sdk-27.0.1\lib" --add-modules javafx.controls,javafx.fxml to the first editable text box.
10. You are now all set to run Main.java

- Demo:
https://youtu.be/alFxxbj0y3M
