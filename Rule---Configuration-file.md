[Nginx location directive](https://www.digitalocean.com/community/tutorials/nginx-location-directive)

# Rule
```

// It is not a requirement that the line ends in a semicolon(;). - optional
server {
    listen                        [ IP: ]PORT [ default_server ];
    *1[ root                      PATH; ]
    *1[ server_name               NAME; ]
    * [ error_page                [ (*DIGIT)(SP) ]   ABSOLUTE_PATH/FILE_NAME.html; ]
    
    location /URI {
        accepted_methods          ( GET | HEAD | POST | PUT | DELETE | ALL );
        *1[ redirect              URI; ]
        *1[ root                  ABSOLUTE_PATH; ]
        *1[ index                 FILE_NAME.html; ] 
        *1[ autoindex             ( on | off ); ]
        *1[ saved_path            PATH;
        *1[ cgi_path_info         FULL_PATH_CGI_EXEC_PROGRAM; ]    
        *1[ cgi_pass              CGI_FILE_NAME; ]
        *1[ client_max_body_size  DIGIT[ K | M ]; ]
    }

    location .CGI_EXTENSION {
        accepted_methods          ( GET | HEAD | POST | PUT | DELETE | ALL );
        *1[ cgi_path_info         FULL_PATH_CGI_EXEC_PROGRAM; ]
        *1[ saved_path            PATH; ]
    }

}
```
---
# Example
```
server {
    listen               127.0.0.1:8080 default_server;
    server_name          spaceX;
    root                 /usr/goinfre/spacex;
    error_page           /www/error.html;
    error_page           404 403 /www/error40X.html;
    error_page           504 503 507 520 /www/error50X.html;

    
    location / {
        accepted_methods GET HEAD;
        root             /www/;
        index            index.html;
        autoindex        on;
        client_max_body_size 200M;
    }

    location /upload {
        accepted_methods POST PUT;
        autoindex        on
        saved_path       /www/upload/; 
    }

    location /github {
        accepted_methods GET HEAD;
        redirect         https://github.com; 
    }

}

server {
    listen               127.0.0.1:8080;
    server_name          spaceX_another_server;
    error_page           /www/error.html;
    client_max_body_size 200M;
    
    location /test/cgi_folder/some_pos {
        accepted_methods PUT POST;
        cgi_pass         some.py;
        cgi_path_info    /www/cgi/;
    }
}

```

<br>

---

<br> 

# Subject Requirement

* Choose the port and host of each ’server’

`listen [ IP: ]PORT;`

<br>

* Setup the server_names or not.

`server_name NAME;`

<br>

* The first server for a host:port will be the default for this host:port

`listen [ IP: ]PORT [ default_server ];`

<br>

* Setup default error pages.

`error_page /custom_40X.html; <- any other case`

`*[ error_page       [1*DIGIT]   PATH/FILE_NAME.html; ] <- specific case`

<br>

* Limit client body size.

`client_max_body_size DIGIT( K | M );`

<br>

---

* Setup routes with one or multiple of the following rules/configuration

```
location URI_RULE {
}
```
<br>

* Define a list of accepted HTTP methods for the route.

` accepted_methods ( GET | POST | PUT | DELETE | ... );`

<br>

* Define a HTTP redirection

` redirect URI; `

<br>

* Define a directory or a file from where the file should be searched

` root DIR; `

<br>

* Turn on or off directory listing.

`autoindex ( on | off );`

<br>

* Set a default file to answer if the request is a directory.

` index FILE;`

<br>

---

* Execute CGI based on certain file extension (for example .php).
Make the route able to accept uploaded files and configure where they should
be saved.

```
  location /upload {
	cgi_pass      CGI_FILE_NAME;
	saved_path    SHOULD_BE_SAVED;
	cgi_path_info CGI_LOCATED_PATH;
  }
```

<br>

* Because you won’t call the CGI directly, use the full path as PATH_INFO.

`cgi_path_info  FULL_PATH_CGI(can be relative path);`

<br>

* Just remember that, for chunked request, your server needs to unchunked
it and the CGI will expect EOF as end of the body.

` chunked로 받고, cgi에게 줄때 EOF 마무리 하기 `

<br>

* Same things for the output of the CGI. If no content_length is returned
from the CGI, EOF will mark the end of the returned data.

` Vice Versa `

<br>

* Your program should call the CGI with the file requested as first argument.

` ?? `

<br>

* The CGI should be run in the correct directory for relative path file access.

` ?? `

<br>



