This can be accomplished in a few different ways.

Use `createinstallmedia` explained [here](https://support.apple.com/en-us/HT201372)

Mounting your USB drive via Terminal is explained [here](http://osxdaily.com/2013/05/13/mount-unmount-drives-from-the-command-line-in-mac-os-x/)


`sudo /Applications/Install\ OS\ X\ El\ Capitan.app/Contents/Resources/createinstallmedia --volume /Volumes/Kingston\ Mac/ --applicationpath /Applications/Install\ OS\ X\ El\ Capitan.app`

The exact volume mount name can be determined by running:
`cd /Volumes` and then `ls`