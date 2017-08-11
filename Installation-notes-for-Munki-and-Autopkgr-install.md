The following are links and installation notes are to support the installation and configuration of Munki and Autopkgr.

[Installation Guide with OS X Server](https://osxdominion.wordpress.com/2015/02/26/setting-up-munki-with-os-x-yosemite-server/)
[Step 2](https://github.com/munki/munki/wiki/Demonstration-Setup#populating-the-repo)

During step 2 I realized I had not put the symlink in the correct location on for the Webserver to read.  Made this change:

`chmod -R a+rX /Users/Shared/munki_repo`and pointed the directory on the server to this location.

In the Server App/Websites, you need to ensure that the default file location of the port 80 server is /Default.

Once Munki is tested, I installed and configured Autopkgr, a great automated way of downloading updated packages to Munki.  
[Autopkgr](https://github.com/lindegroup/autopkgr)

What is not entirely obvious after you have Munki Tools installed and Munki tested as described in the earlier guide, you need to go get Munki Admin, which is a great GUI for managing Munki.  You can find it at the following location:
[Munki Admin](https://github.com/hjuutilainen/munkiadmin)
