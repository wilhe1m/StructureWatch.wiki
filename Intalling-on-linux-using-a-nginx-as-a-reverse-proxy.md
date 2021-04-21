# Setting up a shared structure watch system (linux, nginx)

Basically, sharing data between players is unguarded, this means that anyone who logs in can see:

* Structure notifications/status
* Characters who have logged in
* All notifications in expert view

This leads to obvious issues if using a fully shared instance. There fore you should limit access in some way.

The easiest option is to simply use http basic authentication to keep people without the password out. As a general rule, http basic should be implemented over https. This means that you probably want to setup a simple reverse proxy to manage certificates and authentication/authorization.

For this example we will use nginx for the proxy. sample config files are provided in the /Scripts folder.

This is a simplified view of what you will need to do. If you are a linux rookie you may need to get more help on this stuff. I intended to write a full bash script that automated this but then realized that was not how I wanted to spend my time. Instead this guide is  the sad replacement.

## Steps 
Assumes debian/ubuntu

1. Install Nginx
>`sudo apt install nginx apache2-utils`
> nginx does not include a tool to generate a password file. You will need to install the apache 2 tooling to make the file
> At this point you should be able to view the default web page or get it via curl/wget
2. Create password file
> `sudo htpasswd -c /path/to/file username`
> this will prompt you to create a password.
> The file should be somewhere your webserver can read it.
> You can add other users by omitting the -c  flag
3. Download Structure watch
> Getting the executable is left as an exercise to the reader. The simplest option is to get the latest release for linux via wget and then unzip the releases should not require dotnet to be installed on the server.
4. Configure SW service file
> You will need to editting the appconfig.json file to use a new app_id from [eveonline developers site](https://developers.eveonline.com/). the defautl is to redirect to localhost:5000/api/SSO, and you will need to point it to the correct path. on your server when creating a new application the copy in the client and Secret as well the callbackurl into the config file. The lines to edit are below:

`````
"ClientId": "xxx",
"SecretKey": "xxx",
"CallbackUrl": "https://localhost:5001/api/SSO",
`````  
> You will probably want a dedicated structurewatch user using useradd
> The sample service file should run structure watch automagicaly once you set the path correctly.
> By default it will run on port 5000 http. There is no reason you can use https but it is slower. and since we are assuming that things are local there is not really a good reason to encrypt traffic on the same server.
> You will then need to add the service to systemd. `sudo systemctl install strcutrewatch.service`
5. Configure nginx as a reverse proxy
> a sample config file is provided in /Scripts. The highlights are basically [force http basic ](https://docs.nginx.com/nginx/admin-guide/security-controls/configuring-http-basic-authentication/), and proxy to [http://127.0.0.1:5000](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)
> as always you can edit /etc/nginx/sites-available/default or create a site in the same folder and then symlink to /etc/nginx/sites-enabled
> at this point the stucture watch instance should be available via http. you can confirm this is the case by visiting the url you spcificied in your config file.
6. GET SSL
> This will get youa  free certificate that will encrypt data and prevent nerds from spying on your password.
> `sudo apt install certbot python3-certbot-nginx`
> then you just `sudo certbot --nginx` and follow the prompts. Lo, you have ssl.
7. Final thoughts.
> People hate remembering passwords. So, don't forget you can make urls like: https://username:password@sw.mycorp.space and people won't even now that they logged in.

