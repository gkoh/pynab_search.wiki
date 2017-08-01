Welcome to the pynab_search wiki!

## Installation on nginx

I added the following to a file /etc/nginx/available/pynab
> upstream _pynab {
    server unix:/var/run/uwsgi/app/pynab/socket;
}

server {
    listen 8082;
    server_name server.lan;

    location / {
            try_files $uri @uwsgi;
    }

    location @uwsgi {
            include uwsgi_params;
            uwsgi_pass _pynab;
    }
    location /search {
    alias /opt/pynab_search;
    autoindex on;
    }
}
> 

Now connect to http://server.lan:8082/search/
I clone pynab_search to /opt/pynab_search and made it's permissions readable to nginx

