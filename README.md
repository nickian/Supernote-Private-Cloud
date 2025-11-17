The official Supernote Private Cloud documentation ([Setting Up Your Own Supernote Private Cloud](https://support.supernote.com/Whats-New/setting-up-your-own-supernote-private-cloud-beta)) doesn't yet include a docker-compose file, so I created one to simplify deployment.

During setup, I also discovered the frontend development server was hardcoded to `localhost`, preventing access through a real domain with SSL via Nginx reverse proxy. I resolved this by building the frontend for production and updating the internal Nginx configuration to serve the static files instead of proxying to the development server.

The [official link to the SQL file](https://supernote-privatecloud.supernote.com/cloud/supernotedb.sql) is also broken as of now, so I also provided the file in this repository.

# Supernote Private Cloud Deployment Instructions

## Clone this repository

```
git clone https://github.com/nickian/Supernote-Private-Cloud.git
```

## Set your config vars in the .env file

```
cp .env.example .env
nano .env
```

## Create data directories

```
mkdir -pv {sndata/{db,redis,logs},supernote_data}
```

## Start the Docker Containers

```
docker compose up -d
```

## Nginx configuration

Copy the Nginx config to the `sites-available` folder and name it whatever you'd like.

```
cp nginx.conf /etc/nginx/sites-available/supernote.mydomain.com.conf
```

Open the `supernote.mydomain.com.conf` file and update it with your actual domain name.

Create a symbolic link of the file to the `sites-enabled` directory:

```
sudo ln -s /etc/nginx/sites-available/supernite.nick.place.conf /etc/nginx/sites-enabled/
```

Check the configuration status and reload the config in Nginx:

```
sudo nginx -t
sudo systemctl reload nginx
```

Build the frontend for production instead of running the dev server:

```
docker compose exec supernote-service bash -c "cd /home/supernote/cloud && npm run build"
```

Update the Nginx config inside the container:

```
docker compose exec supernote-service sed -i 's|proxy_pass http://127.0.0.1:9888;|root /home/supernote/cloud/dist;\n                try_files $uri $uri/ /index.html;|' /etc/nginx/nginx.conf
```

Restart the service:

```
docker compose restart supernote-service
```

For good measure, also restart Nginx on the host again:

```
sudo systemctl reload nginx
```

Go to your Supernote Private Cloud domain in your browser and check that there aren't any errors in the console.

# More Errors Still Occurring

Even though I was initially able to register my account on my Private Cloud server, log in on the device, and initiate a sync, I would still run into errors mid sync and the device would never finish syncing.

> "Private Cloud Sync Failed. Network connection failure."

After shutting down the server and rebuilding it with these same instructions, I logged out and turned off the "Private Cloud" toggle in the device settings under "Security & Privacy." Then, I re-enabled it and re-entered the address and credentials to log in. 

Now it will not let me log in on the device. It works just fine when logging in with the browser, but the device still seems to associate itself with a previous account. 

When trying to log back in on the new Private Cloud server, I see:

> Unable to log in. Please log in with the Private cloud account linked to this Supernote: me@mydomain.com

It also won't let me log in with a new account under a new email address. It shows this same message.

Also, while I am able to log in on the Supernote Partner app, I frequently see this message when trying to sync:

> "Private Cloud Sync Failed. Network connection failure."

# Conclusion

There are still a ton of quirks to work out before this is a viable alternative to reliably host your own server and sync files locally.

Maybe the errors I'm encountering are occuring because I'm trying to use a real production domain name. The app should be set up to use a simple Docker Compose deployment that is compatible with a real domain behind SSL.