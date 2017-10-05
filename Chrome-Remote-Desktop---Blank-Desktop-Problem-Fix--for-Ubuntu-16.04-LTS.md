If you try to connect with default installation of Chrome Remote Desktop, you will see blank desktop in Ubuntu 16.04 because it is trying to create a new session in unity. You need change configuration file for use your own session. 

I recommend to take ownership of `/opt/google/chrome-remote-desktop` folder if you wanna use gedit or similar gui based editor. You may have some problems open text editors with sudo. 

For take ownership of folder `sudo chown -R $USER:$USER /opt/google/chrome-remote-desktop/`

Now you can edit chrome-remote-desktop file

Destination : `/opt/google/chrome-remote-desktop/chrome-remote-desktop`

In the file : 

Set the display number to 0:> > 
* `FIRST_X_DISPLAY_NUMBER = 0`

Comment:
* `#while os.path.exists(X_LOCK_FILE_TEMPLATE % display):`
* `# display += 1`
* `#relaunch_times.append(x_server_inhibitor.earliest_relaunch_time)`

> If you don`t comment to relaunch line, you connection will be ended after 15 errors because of session duplication. With this comment you will have a solid connection.

