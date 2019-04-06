# **Welcome to the temp-report wiki!**

## Description:

temp-report is a small project to monitor the temperature of a room and report the temperature to a list of users via email. It also supports replying to emails sent to it, logging and sending to users based off of keywords send in the subject.

## Installation:
  * `git clone https://github.com/Dragon8oy/temp-report.git`
  * `./install.sh`
- ### OR:
  * Make sure OneWire is enabled
  * `git clone https://github.com/Dragon8oy/temp-report.git` - Download the code
  * `sudo pip3 install w1thermsensor matplotlib pillow numpy cython setuptools && sudo apt install tmux htop libopenblas-base libopenblas-dev gfortran gcc -y` - Install dependencies and build dependencies
  * If you have under 1GB free ram: `sudo /bin/dd if=/dev/zero of=/var/swap.temp bs=1M count=1024 && sudo /sbin/mkswap /var/swap.temp && sudo chmod 600 /var/swap.temp && sudo /sbin/swapon /var/swap.temp`
  * `git clone https://github.com/scipy/scipy.git && cd scipy && python3 setup.py build && sudo python3 setup.py install && cd ../ && rm -rf scipy`
  * `sudo swapoff /var/swap.temp && sudo rm /var/swap.temp`
  * `python3 temp.py -c`
  * `rm -rf install/`
  * Add `@reboot tmux new-session -d -s temp_report 'cd /home/pi/temp-report && /usr/bin/python3 temp.py; exec bash -i'` to `crontab -e` to have the program start on boot
  * Add `@reboot tmux new-session -d -s temp_listener 'cd /home/pi/temp-report && /usr/bin/python3 listener.py; exec bash -i'` to `crontab -e` to have the email reply bot start on boot
  * Add your credentials for emailing and email addresses you want to send temperatures to to the mailing list

## Commands and notes:

  * `tmux att -t temp_report` : Connect to the tmux session for the automated email and view temperatures
  * `tmux att -t temp_listener` : Connect to the tmux session for the automated reply bot and view any errors
  * Make sure OneWire is enabled

- ### Arguments:
   * `python3 temp.py -h` : View the argument help page for the program
   * `python3 temp.py -c` : Create a new config file for the program
   * `python3 temp.py -cs`: Update the config with any missing lines
   * `python3 temp.py -a` : View, edit, add or delete lines of the address list
   * `python3 temp.py -s` : Change the sender address for the alert
   * `python3 temp.py -p` : Update the password for the sender address used
   * `python3 temp.py -n` : Change the name of the sender
   * `python3 graph.py [int]` :Optional integer number of readings to plot
  

## Files and uses:

 - #### temp.py          : Main program
 - #### listener.py      : Python script to reply to inbound emails
 - #### graph.py         : Generates a graph of the most recent temperatures
 - #### data_edit.py     : Python script to edit csv
 - #### autostart.sh     : A handler for the systemd jobs
 - #### install.sh       : Installs the program and it's dependencies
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
  * scipy

- ### Source / Package Manager
  * Tmux
-   #### Recommended:
    * Htop

- ### Build:
-   #### Python / Pip:
    * numpy - required for scipy after build
    * cython
    * setuptools

-   #### Source / Package Manager:
    * libopenblas-base, libopenblas-dev
    * gcc
    * gfortran

### Wiring Diagram:

![alt text](https://farm5.staticflickr.com/4215/35139160190_cea3435a09_b_d.jpg)
- Diagram credit: [Les Pounder](https://bigl.es/author/les/ "Les Pounder")