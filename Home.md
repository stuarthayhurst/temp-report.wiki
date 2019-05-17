# **Welcome to the temp-report wiki!**

## Description:

temp-report is a small project to monitor the temperature of a room and report the temperature to a list of users via email. It also supports replying to emails sent to it, logging and sending to users based off of keywords send in the subject.


## Commands and notes:

- Use `python3 temp.py -h` to view help
- Use `tmux att -t temp_report` to view the program
- Use `tmux att -t temp_listener` to view the email reply bot
- Use `tmux att -t temp_log` to view the automatic temperature log
- Use `tmux att -t temp_web` to view the web frontend log
- Run `./install.sh -s` to allow the program to start on boot
- After an update, run `python3 temp.py -cs` to update the config with any new lines
- You can use `./import.sh -h` to import and export csv files
- Graph can analyse the log as a stand alone `python3 graph.py --start 2019/04/11-00:00 --dur 1w`
- **A Pi 3 or better is strongly recommended**

```
usage: Graph.py charts range of times from a temperature log
       [-h] [-l LINES] [-s START] [-e END] [-d DUR]

optional arguments:
  -h, --help            show this help message and exit
  -l LINES, --lines LINES
                        Number of tailing log lines to plot
  -s START, --start START
                        Start date YYYY/MM/DD-HH:MM
  -e END, --end END     End date YYYY/MM/DD-HH:MM
  -d DUR, --dur DUR     Duration: Hours, Days, Weeks, e.g. 2W for 2 weeks
```

### Wiring Diagram:

![alt text](https://farm5.staticflickr.com/4215/35139160190_cea3435a09_b_d.jpg)
- Diagram credit: [Les Pounder](https://bigl.es/author/les/ "Les Pounder")