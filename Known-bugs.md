# Audio Resource is busy
## Possible issue #1
Another application using your sound at the same time
## Possible issue #2
A **pulseaudio** "classical" server running.
Just uninstall/disable PA if you don't use it or use **a system-wide installation**:

Edit `/etc/systemd/system/pulseaudio.service` and put:
```
[Unit]
Description=Pulse Audio

[Service]
Type=simple
ExecStart=/usr/bin/pulseaudio --system --disallow-exit --disable-shm --exit-idle-time=-1

[Install]
WantedBy=multi-user.target
```
Then do:
```bash
systemctl daemon-reload
systemctl enable pulseaudio.service
```
Finally, edit `/etc/pulse/client.conf`, uncomment and set autospawn to no:
```
 autospawn = false
```
You must then reboot to for changes to take effect