# Grep-for-critical-error

Language: Bash (Shell)  

The Scenario You have a directory full of application logs. Your manager wants a quick report of all "CRITICAL" errors, but only from files that were generated today.  
The Task Write a script named report.sh that does the following:  
- Searches for the string "CRITICAL" in all files ending in .log within the current directory.
- Extracts only the filename and the error message (not the full path).
- Saves the output into a new file called today_errors.txt.
- If no critical errors are found, the script should print "System Healthy" to the terminal.
