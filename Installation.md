## Installation:
- ### Automatic:
  * `sudo apt install git`
  * `git clone https://github.com/Dragon8oy/temp-report.git`
  * `./install.sh`
- ### Manual:
  * Make sure OneWire is enabled
  * Make sure you have already completed the wiring, as shown in the diagram at the bottom of the page
  * `git clone https://github.com/Dragon8oy/temp-report.git` - Download the code
  * Install dependencies, listed at the bottom of the page
  * If you have under 2GB free ram: `sudo /bin/dd if=/dev/zero of=/var/swap.temp bs=1M count=2048 && sudo /sbin/mkswap /var/swap.temp && sudo chmod 600 /var/swap.temp && sudo /sbin/swapon /var/swap.temp`

  * `git clone https://github.com/scipy/scipy.git && cd scipy && python3 setup.py build && sudo python3 setup.py install && cd ../ && rm -rf scipy`

  * `sudo swapoff /var/swap.temp && sudo rm /var/swap.temp`
  * `python3 temp.py -c`
  * `rm -rf install/`
  * `./install.sh -s`
  * Add your credentials for sending emails and email addresses you want to send alerts to to the mailing list

## Dependencies:
All required and recommended packages are automatically installed when running the installer

- ### Python / Pip
  * Python 3.6+
  * flask
  * w1thermsensor
  * matplotlib
  * scipy
  * numpy
  * cython
  * setuptools

- ### Source / Package Manager
  * Tmux
  * libopenblas-dev && libopenblas-base
  * gcc && g++
  * build-essential && gfortran
-   #### Recommended:
    * Htop

## Wiring diagram:

![alt text](https://farm5.staticflickr.com/4215/35139160190_cea3435a09_b_d.jpg)
- Diagram credit: [Les Pounder](https://bigl.es/author/les/ "Les Pounder")