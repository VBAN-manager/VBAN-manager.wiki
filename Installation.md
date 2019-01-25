 * Install [VBAN for Linux](https://github.com/quiniouben/vban)
 * Copy all this repo to an apache2/php server webroot
 * Edit **/etc/sudoers.d/mount** or create it and add:
 ```
 www-data ALL=(ALL:ALL) NOPASSWD:/var/www/html/script/vban.sh
 ```
:arrow_forward: replace */var/www/html/* with the path of your install if needed

:arrow_forward: for Arch Linux and maybe others systems, you have to replace **www-data** with **http** because Apache is not using the same user name
 * Open your computer's IP with a browser

See: [Known bugs](Known-bugs)