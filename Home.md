# Welcome to the quicksg wiki!

quicksg is a terminal program with some use cases:

(1) quicksg can find the current /sg thread and open a browser tab
containing that thread.

(2) quicksg can additionally with the '-f' option provide a list
of all open threads on the /pol catalog.

(3) quicksg can also find the current sg thread and any additional
threads containing additionally specified search terms
( up to a total of 2 ). It should be noted that the search terms
 are case sensitive.

Glory to Assad in Damascus!

## Usage:

     quicksg
     quicksg [-h -v -f -s]
     quicksg [-f FIND [default: /sg]]
     quicksg [-s SEARCHTERMS SEARCHTERMS SEARCHTERMS [default: /sg]]
     quicksg [-h | --help]
     quicksg --version

## Options:

    -h --help    Show this screen and exit.
    -f --find  FIND  --find=FIND    Get all OP threads on the catalog
    -s --search  SEARCHTERMS  --search=SEARCHTERMS     Search the catalog and
     present OP threads containing term, and open a new tab in browser for each.
    -v --version     Show version and exit.


## Installation 

To install quicksg on Debian derivatives:

1. Download and install the .deb package in the repository, and install it with the usual

    $>sudo dpkg -i folder_u_downloaded to/quicksg.deb

alternatively, if you want you can get the executable from the usr/bin folder and run it with

    $>./quicksg

### Rolling your own

2. You can also take the folder structure in the repository, copy it across to a folder on your machine and

    $>sudo dpkg-deb --build ~/folder_u_downloaded to/quicksg/
 
followed by the install instruction in step 1 above - i.e.

    $>sudo dpkg -i folder_u_downloaded to/quicksg.deb


## Windows Users

I am not a Windows user, so I have not looked in on the Windows executable creation cycle. If you have some advice let me know, otherwise Windows is likely to remain unsupported or delayed. 

However, all is not lost! You can take the Python3 quicksg.py file, place it into some directory and run it from there. I assume you will need to install python and the relevant modules ( see script ).
Once you have all of this executing the code is a matter of typing:

    $>python3 quicksg.py [Options - see above usage guide]

It won't be as convenient as running from commandline, but it should fetch and open a firefox tab with the current /sg thread.