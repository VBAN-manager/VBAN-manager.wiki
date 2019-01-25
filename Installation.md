 * Install [VBAN for Linux](https://github.com/quiniouben/vban)
 * Copy all this repo to an apache2/php server webroot
 * Edit **/etc/sudoers.d/mount** or create it and add:
   ```
   www-data ALL=(ALL:ALL) NOPASSWD:/var/www/html/script/vban.sh
   ```
   :arrow_forward: replace */var/www/html/* with the path of your install if needed

   :arrow_forward: for Arch Linux and maybe others systems, you have to replace **www-data** with **http** because Apache is not using the same user name
 * Install service:
   ```
   cp vban@.service /lib/systemd/system/vban@.service
   ```
   :arrow_forward: Edit the service with `sudo nano /lib/systemd/system/vban@.service` and replace all occurrences of */var/www/html/* with the path of your install if needed

   :arrow_forward: If you're not on a Raspberry Pi you may have also to change `User=pi` to your username

 * Execute `systemctl daemon-reload`
 * Open your computer's IP with a browser

See: [Known bugs](Known-bugs)