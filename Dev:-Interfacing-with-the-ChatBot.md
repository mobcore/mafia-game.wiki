# IGNORE THIS BECAUSE THIS DOESN'T WORK YET =(
https://developer.pidgin.im/wiki/UsingPidginMercurial
- This doesn't interact with facebook I don't think rather its one chat client

https://github.com/jcbrand/converse.js
- This one too

http://www.profanity.im/
https://www.openhub.net/p/profanity/
http://www.profanity.im/images/prof-1.png/
- This one written in C looks most promising and really complicated

https://github.com/GNOME/empathy
- This one is promising too and in C but also complicated

https://github.com/dtompkins/fbcmd
- Facebook in terminal

https://github.com/oconnor663/fbmessenger
- Facebook chat interface in python which no longer works.

# Setting up pyfacebook 

pyfacebook is a Python library that let's us interface with the Facebook Messenger. This is how we can control our admin chatbot to interact with the players.

pyfacebook came from a GitHub project that you can find info for here: https://github.com/sciyoshi/pyfacebook/

## Installing pyfacebook

Navigate to /Mafia-Game-/libs/pyfacebook and run

>sudo python setup.py install

You may encoutner an error saying that there is no module named setuptools. In that case, you'll have to additionally install setuptools 

>wget https://bootstrap.pypa.io/ez_setup.py -O - | sudo python

If the terminal seems to hang, it's because it's actually waiting for you to enter your [sudo] password, except the prompt for your password got muddled in the output. Just type your sudo password and it'll install setuptools for your Python.


## Installing Perl

>sudo apt-get install perl

### Installing Net::XMPP

>sudo apt-get install perl-doc
>
>sudo cpan
>
>cpan1> install Net::XMPP

### Configuring Net::XMPP

Give yourself write permissions
>sudo chmod 777 /usr/local/share/perl/5.14.2/XML/Stream.pm

Open the file:
>sudo gedit /usr/local/share/perl/5.14.2/XML/Stream.pm

Find and change the following line from:
>$self->{SIDS}->{default}->{ssl_ca_path} = '';

to:

>$self->{SIDS}->{default}->{ssl_ca_path} = '/etc/ssl/certs';

Restore permissions
>sudo chmod 444 /usr/local/share/perl/5.14.2/XML/Stream.pm
