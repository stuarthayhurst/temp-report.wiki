## Commands and notes:

- Use `python3 temp.py -h` to view help
- Use `tmux att -t temp_report` to view the program
- Use `tmux att -t temp_listener` to view the email reply bot
- Use `tmux att -t temp_log` to view the automatic temperature log
- Use `tmux att -t temp_web` to view the web frontend log
- Run `./install.sh -s` to allow the program to start on boot
- After an update, run `python3 temp.py -cs` to update the config with any new lines
- You can use `./import.sh -h` to import and export csv files
- See wiki for more information

- ### Arguments:
  #### Python:
   * `python3 temp.py -h` : View the argument help page for the program
   * `python3 temp.py -c` : Create a new config file for the program
   * `python3 temp.py -cs`: Update the config with any missing lines
   * `python3 temp.py -a` : View, edit, add or delete lines of the address list
   * `python3 temp.py -s` : Change the sender address for the alert
   * `python3 temp.py -p` : Update the password for the sender address used
   * `python3 temp.py -n` : Change the name of the sender
   * `python3 graph.py [int]` :Optional integer number of readings to plot

  #### Bash:
   * `./install.sh -h` : Display help page and exit
   * `./install.sh -d` : Install dependencies and exit
   * `./install.sh -p` : Install Python and exit
   * `./install.sh -s` : Generate and add systemd jobs
   * `./install.sh -r` : Remove the swapfile the program creates if it crashed before cleanup
   * `./import.sh -h` : Display help page and exit
   * `./import.sh -e` : Export configs, sender credentials and recipient addresses
   * `./import.sh -i` : Import configs, sender credentials and recipient addresses
   * `./import.sh -t` : Export temps.log aswell
   * `./import.sh -s` : Send export.zip to another machine on the local network