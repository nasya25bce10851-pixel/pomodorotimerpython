# pomodorotimerpython
A simple, customizable Pomodoro Technique timer implemented in Python for use in the command line interface. It helps manage work intervals and breaks to maximize focus and productivity.

FEATURES

Customizable Cycles: Define the duration for work, short breaks, and long breaks, along with the total number of cycles.
Real-Time Console Countdown: Displays the remaining time in MM:SS format directly in the terminal.
Interactive Control: Allows the user to pause and stop the timer sequence between work and break sessions.
Cycle Management: Automatically transitions between Work, Short Break, and Long Break periods.
Repeat Option: Prompts the user to repeat the entire set of cycles once the long break is finished.

REQUIREMENTS

This is a pure Python script and requires only standard libraries.
Python 3.x
The standard time module (included with Python)

SETUP AND INSTALLATION

Clone the Repository (if applicable) or Save the Script:
If your script is named pomodoro_timer.py, save it to your desired location.

Ensure Python is Installed:
Verify your Python installation by running:

USAGE:

To start the timer, run the script directly from your terminal.
The program will immediately prompt you to set the parameters for your session.


PAUSE AND STOP CONTROLS:

The handle_pause_stop function is triggered between each session (i.e., after a work session ends and before a break starts).
p (Pause): Pauses the program's execution until you press Enter to resume.
s (Stop): Immediately terminates the entire Pomodoro session.
Enter (Continue): Proceeds directly to the next phase (Work or Break).

PERSISTENCE:

The current version of the timer does not include any persistence features.
It does not save your chosen time intervals or cycle count between runs.
It does not log the history of your completed Pomodoro sessions.
All data is ephemeral and cleared when the program terminates.

