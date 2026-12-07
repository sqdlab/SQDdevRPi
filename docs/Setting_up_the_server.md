# Setting up the Raspberry Pi SCPI server

First ensure that the initial [Raspberry Pi setup](Setting_up_the_RPi.md) has been done. Now using the `rc.local` method, the appropriate Python script shall be run on startup to setup the server. First SSH into the Raspberry Pi and run:

```bash
sudo nano /etc/rc.local
```

Go down to some point just after the comments (that is, before the `exit` command) and enter:

```bash
python /home/pi/SQDdevRPi/SCPI_Server/pi_server.py
```

noting to modify the directory as appropriate. Now hit `CTRL-X`, `y` and `ENTER` to save the document. After restarting the Raspberry Pi, the SCPI server should be functional. In case this file does not exist previously, add the header `#!/bin/sh -e`, add a footer `exit 0` and then set permissions via:

```bash
sudo chmod +x /etc/rc.local
```

Check that it's running on startup by running (in SSH):

```bash
ps aux | grep python
```
