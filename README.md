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

USAGE

To start the timer, run the script directly from your terminal.
The program will immediately prompt you to set the parameters for your session.


PAUSE AND STOP CONTROLS

The handle_pause_stop function is triggered between each session (i.e., after a work session ends and before a break starts).
p (Pause): Pauses the program's execution until you press Enter to resume.
s (Stop): Immediately terminates the entire Pomodoro session.
Enter (Continue): Proceeds directly to the next phase (Work or Break).

PERSISTENCE

The current version of the timer does not include any persistence features.
It does not save your chosen time intervals or cycle count between runs.
It does not log the history of your completed Pomodoro sessions.
All data is ephemeral and cleared when the program terminates.

TESTING

Since this is a command-line utility, testing involves manual verification of the timer's behavior and input handling.

1. Functionality Check

Use very short intervals (e.g., 0.1 minutes for 6 seconds) to quickly verify the flow.
Setup for Test: Run the script and input:
Work: 0.1 (or 1, if you want a full minute)
Short Break: 0.1
Long Break: 0.1
Cycles: 2
Verify Flow: Ensure the timer transitions correctly through:
Work 1 -> Check for Pause/Stop -> Short Break 1 -> Check for Pause/Stop -> Work 2 -> Check for Pause/Stop -> Long Break -> Repeat Prompt.
Verify Stop: When prompted Press 'p' to pause, 's' to stop..., enter s and confirm the script exits immediately.
Verify Pause: When prompted, enter p, confirm the message Timer paused. Press 'Enter' to resume., press Enter, and confirm the script continues the flow.


2. Input Validation Check

Verify that the input validation works as expected in the get_valid_input function.
When prompted for any time interval or cycles, enter:
Zero (0): Should prompt Invalid input. Please enter a positive integer.
Negative Number (-5): Should prompt Invalid input. Please enter a positive integer.
Text/Non-Integer (abc): Should prompt Invalid input. Please enter a positive integer.
After invalid input, enter a valid positive integer and confirm the program proceeds.

