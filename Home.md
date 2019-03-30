# **Welcome to the temp-report wiki!**

## Description:

temp-report is a small project to monitor the temperature of a room and report the temperature to a list of users via email. It also supports replying to emails sent to it, logging and sending to users based off of keywords send in the subject or a database.

## Installation:
  * `git clone https://github.com/Dragon8oy/temp-report.git` - Download the code
  * `sudo pip3.6 install w1thermsensor matplotlib pillow && sudo apt install tmux` - Install dependencies

## Commands and notes:

  * `tmux att -t temp_report` : Connect to the tmux session and view temperatures
  * Make sure OneWire is enabled
  * Add 'Scatter' or 'Line' to change the graph type the program replies with on that email

- ### Arguments:
   * `python3.6 temp.py -h` : View the argument help page for the program
   * `python3.6 temp.py -c` : Create a new config file for the program
   * `python3.6 temp.py -cs`: Update the config with any missing lines
   * `python3.6 temp.py -a` : View, edit, add or delete lines of the address list
   * `python3.6 temp.py -s` : Change the sender address for the alert
   * `python3.6 temp.py -p` : Update the password for the sender address used
   * `python3.6 temp.py -n` : Change the name of the sender
   * `python3.6 graph.py [int]` :Optional integer number of readings to plot
  

## Files and uses:

 - #### temp.py          : Main program
 - #### listener.py      : Python script to reply to inbound emails
 - #### graph.py         : Generates a graph of the most recent temperatures
 - #### data_edit.py     : Python script to edit csv
 - #### addresses.csv    : File for storing recipient addresses
 - #### sender.csv       : File for storing sender credentials
 - #### config.csv       : File for storing configs
 - #### temp-records.csv : Stores highest and lowest temperature recorded
 - #### temps.log        : File for temperature logging

## Dependencies:

- ### Python / Pip
  * Python 3.6+
  * w1thermsensor
  * matplotlib
  * pillow

- ### Source / Package Manager
  * Tmux

### Wiring Diagram:

![alt text](https://farm5.staticflickr.com/4215/35139160190_cea3435a09_b_d.jpg)
- Diagram credit: [Les Pounder](https://bigl.es/author/les/ "Les Pounder")