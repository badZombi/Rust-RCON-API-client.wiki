Welcome to the Rust-RCON-API-client wiki!


Im just keeping notes here for now... feel free to ignore.

Heroku was a PITA for both client and API. Trying a quick setup on DO... kinda following this guide:

https://www.digitalocean.com/community/tutorials/how-to-host-multiple-web-sites-with-nginx-and-haproxy-using-lxd-on-ubuntu-16-04

instaed of web1, web2 etc I did rconapi and client both as subdomains of rustard.com

rconapi on port 8000 and client on port 5001   - had to explicitly tell python to listen on the container IP for it to work, the node app just worked out of the box. I currently have postgres running in the client container... will probably want to change that soon. 

set up the db something like this:

create database rustard;
CREATE user rustard_u with password 'password';
grant all privileges on database rustard to rustard_u;

then go to a python prompt:
`>>> from app import db`
`>>> db.create_all()`

That should build your initial tables as outlined in the sqlalchemy models

 ...

For now it can be accessed via an ssh tunnel to the host machine.

postgres config will need to be set to listen on all addresses:
sudo find / -name "postgresql.conf"
uncomment the line and edit to *:
listen_addresses = '*'

then 
sudo find / -name "pg_hba.conf"
add this as the first line:
host  all  all 0.0.0.0/0 md5

you should then be able to connect with clients like postico

and

https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-16-04