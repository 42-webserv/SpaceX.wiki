```
server {
    listen               [ IP: ]PORT [ default_server ];
    server_name          NAME [ *NAME ];
    error_page           PATH/FILE_NAME.html;
    client_max_body_size DIGIT( K | M );
    
    location /URI {
        accepted_methods ( GET | HEAD | POST | PUT | DELETE );
        redirect         URI;
        root             PATH;
        index            FILE_NAME.html;
        autoindex        ( on | off );
        cgi_pass         CGI_FILE_NAME;
        save_path        PATH;
        cgi_path_info    ( FULL_PATH_CGI | RELATIVE_PATH_CGI );    

  }
}

```