The main resource I used for this build can be found [here.](https://www.howtoforge.com/tutorial/how-to-install-moodle-32-on-ubuntu-16-04/)

Ubuntu 17.10 server uses systems-networkd.  Typically the path `/etc/network/interfaces` was used to set a static IP address on the server.  [This](https://askubuntu.com/questions/967695/ubuntu-17-10-will-not-accept-static-ip) resource is helpful to learn where settings are now managed with systemd.

Moodle's [resources](https://docs.moodle.org/34/en/Installing_Moodle#Start_Moodle_install) were also valuable.  