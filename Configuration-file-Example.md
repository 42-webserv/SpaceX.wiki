## RULE
```
server {
    listen               [ IP: ]PORT [ default_server ];
    server_name          NAME;
    error_page           PATH/FILE_NAME.html;
    client_max_body_size DIGIT( K | M );
    
    location /URI {
        accepted_methods ( GET | HEAD | POST | PUT | DELETE );
        redirect         URI;
        root             PATH;
        index            FILE_NAME.html;
        autoindex        ( on | off );
        cgi_pass         CGI_FILE_NAME;
        saved_path        PATH;
        cgi_path_info    ( FULL_PATH_CGI | RELATIVE_PATH_CGI );    

    }
}
```
---
## EXAMPLE
```
server {
    listen               127.0.0.1:8080 default_server;
    server_name          spaceX;
    error_page           ./www/error.html;
    client_max_body_size 200M;
    
    location / {
        accepted_methods GET HEAD;
        root             ./www/;
        index            index.html;
        autoindex        on;
    }

    location /upload {
        accepted_methods POST PUT;
        autoindex        on
        saved_path       ./www/upload/; 
    }

    location /github {
        accepted_methods GET HEAD;
        redirect         https://github.com; 
    }

}

server {
    listen               127.0.0.1:8080;
    server_name          spaceX_another_server;
    error_page           ./www/error.html;
    client_max_body_size 200M;
    
    location /test/cgi_folder/some_pos {
        accepted_methods PUT POST;
        cgi_pass         some.py;
        cgi_path_info    ./www/cgi/;
    }
}

```