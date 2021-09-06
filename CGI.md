_In computing, Common Gateway Interface (CGI) is an interface specification that enables web servers to execute an external program, typically to process user requests._

## 📖 Documentation
https://en.wikipedia.org/wiki/Common_Gateway_Interface \
⭐ https://datatracker.ietf.org/doc/html/rfc3875 \
http://www.wijata.com/cgi/cgispec.html#4.0 \
https://www.ibm.com/docs/en/i/7.3?topic=information-environment-variables \
⭐ https://www.jmarshall.com/easy/cgi/cgi_footnotes.html#otherenv \
https://computer.howstuffworks.com/cgi.htm \
https://www.tutorialspoint.com/python/python_cgi_programming.htm \
https://perso.liris.cnrs.fr/lionel.medini/enseignement/M1IF03/Tutoriels/Tutoriel_CGI_SSI.pdf \
https://docs.python.org/3/library/cgi.html \
https://stuff.mit.edu/afs/sipb/machine/anxiety-closet/apachessl/apache_1.3.27/htdocs/manual/cgi_path.html.fr \
http://www.cgi101.com/book/ch3/text.html \
👍 https://help.superhosting.bg/en/cgi-common-gateway-interface-fastcgi.html

## 📝 Notes

The **server** communicates with the **script** in two ways :
1. Environment variables
2. STDIN/STDOUT

Most of important HTTP headers for the called script are set in an environment of _meta-variables_ by the server. The rest, like the body, is sent to **STDIN** so the script process can read it with fd0.

The whole response from the **CGI** is sent to **STDOUT** so the server has to retrieve HTTP header, plus the optionnal body, from it.

Here is a list of which has to be implemented :

### Meta-Variables table
| Meta-Variable      | Data origin   | Notes                                      |
| ------------------ |:-------------:| ------------------------------------------|
| CONTENT_LENGHT     | Request   | The server MUST set this meta-variable if and only if the request is accompanied by a message body entity. The CONTENT_LENGTH value must reflect the length of the message-body |
| CONTENT_TYPE       | Request   | The server MUST set this meta-variable if an HTTP Content-Type field is present in the client request header. |
| GATEWAY_INTERFACE  | Static    | It MUST be set to the dialect of CGI being used by the server to communicate with the script. Example: CGI/1.1 |
| PATH_INFO          | Request   | Extra "path" information. It's possible to pass extra info to your script in the URL, after the filename of the CGI script. For example, calling the URL `http://www.myhost.com/mypath/myscript.cgi/path/info/here` will set PATH_INFO to "/path/info/here". Commonly used for path-like data, but you can use it for anything. |
| PATH_TRANSLATED    | Req/Conf  | The PATH_TRANSLATED variable is derived by taking the PATH_INFO value, parsing it as a local URI in its own right, and performing any virtual-to-physical translation appropriate to map it onto the server's document repository structure. More info here: [rfc3876](https://datatracker.ietf.org/doc/html/rfc3875#section-4.1.6) |
| QUERY_STRING       | Request   | When information is sent using a method of GET, this variable contains the information in a query that follows the "?". The string is coded in the standard URL format of changing spaces to "+" and encoding special characters with "%xx" hexadecimal encoding. The CGI program must decode this information. |
| REQUEST_METHOD     | Request   | Contains the method (as specified with the METHOD attribute in an HTML form) that is used to send the request. Example: GET |
| REMOTE_ADDR        | Core      | Contains the IP address of the remote host (web browser) that is making the request, if available. _Coming from accept()_ - Example: 10.10.2.3 |
| SCRIPT_NAME        | Request   | The path part of the URL that points to the script being executed. It should include the leading slash. Example: /cgi-bin/hello.pgm |
| SERVER_NAME        | Conf/Core | Contains the server host name or IP address of the server. Example: 10.9.8.7 |
| SERVER_PORT        | Core      | Contains the port number to which the client request was sent. |
| SERVER_PROTOCOL    | Static    | HTTP/1.1 |
| SERVER_SOFTWARE    | Static    | Webserv |

### script-URI / meta-variables mapping
| a | \<scheme\> | "://" | \<server-name\> | ":" | \<server-port\> | \<script-path\> | \<extra-path\> | "?" | \<query-string\> |
|---|-----------|-------|-----------------|-----|-----------------|-----------------|----------------|-----|------------------|
| b | \<SERVER_PROTOCOL\> | "://" | \<SERVER_NAME\> | ":" | \<SERVER_PORT\> | \<SCRIPT_NAME\> | \<PATH_INFO\> | "?" | \<QUERY_STRING\> |
| c | \<http\> | "://" | \<website.org\> | ":" | \<80\> | \</cgi-bin/search.cgi\> | \<\> | "?" | \<searchTerm=HTML\> |
| c | \<http\> | "://" | \<website.org\> | ":" | \<80\> | \</web\> | \<\> | "?" | \<q=test\> |
| c | \<http\> | "://" | \<website.org\> | ":" | \<80\> | \</mypath/myscript.cgi\> | \</path/info/here\> | "?" | \<v=4hD5kl2n0\> |

*a: [script-URI](https://datatracker.ietf.org/doc/html/rfc3875#section-3.3)* \
*b: corresponding meta-variable* \
*c: examples*

### CGI & fastCGI
CGI is an executable script or binary which uses meta-variables & stdin to interpret or/and process data. For example if the **REQUEST_METHOD** is `GET`, it would retrieve targeted data from a database. Else if it would be `POST` it could write processed query string into a database. \
Each request to a cgi starts the binary then ends it whereas fastCGI is a server with its program 'always' running. \
**Nginx** solely handles fastCGI and we can configure it to connect with, for example, the fastCGI php-fpm server for each '.php' match. \
Our **webserv** program only handles CGI and has to execute any script when it matches with the configured mapping. As we don't handle regex, we can't make any match with 'all .php' in a location block to call the matching script. Nevertheless we can choose to indicate the path to a cgi for its matching file extension, like this : `cgi_ext .php /var/www/webiste/cgi-bin/php.cgi`

### Some examples
With this given configuration :
```
server {
  listen 0.0.0.0:8080;
  server_name website;

  location / {
    root /var/www/website;
    cgi_ext  .php /var/www/website/cgi-bin/php.cgi;
  }

  location /foo {
    root /var/www/website/users/;
    cgi_ext  .php /var/www/website/cgi-bin/phpfoo.cgi;
  }
}
```
Let's say we have the folowing URL: `http://website.org:8080/foo/test.php/this%2eis%2epath%3binfo?query=string` \
And so this http target : `/foo/test.php/this%2eis%2epath%3binfo?query=string`. \
**PATH_INFO** is : `/this.is.the.path;info` \
An internal URI is constructed from the scheme, server location and the \
*URL-encoded PATH_INFO*: `http://website.org:8080/this%2eis%2epath%3binfo?query=string` \
This would then be translated to a location in the server's document repository, perhaps a filesystem path something like this ▶️ \
**PATH_TRANSLATED** is : `/var/www/website/users/this.is.the.path;info` \
**SCRIPT_NAME** could be : `/foo/test.php` or `/var/www/website/cgi-bin/test.php` ? Perhaps 1st solution ...