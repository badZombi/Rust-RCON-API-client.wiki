Welcome to the Rust-RCON-API-client wiki!


Im just keeping notes here for now... feel free to ignore.

Heroku was a PITA for both client and API. Trying a quick setup on DO... kinda following this guide:

https://www.digitalocean.com/community/tutorials/how-to-host-multiple-web-sites-with-nginx-and-haproxy-using-lxd-on-ubuntu-16-04

instaed of web1, web2 etc I did rconapi and client both as subdomains of rustard.com

rconapi on port 8000 and client on port 5001   - had to explicitly tell python to listen on the container IP for it to work, the node app just worked out of the box. I currently have postgres running in the client container... will probably want to change that soon because I cant figure out how to connect to it with a gui, even using an ssh tunnel.

and

https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-16-04