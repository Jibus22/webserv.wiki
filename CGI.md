_In computing, Common Gateway Interface (CGI) is an interface specification that enables web servers to execute an external program, typically to process user requests._

## 📖 Documentation
https://en.wikipedia.org/wiki/Common_Gateway_Interface \
https://datatracker.ietf.org/doc/html/rfc3875 \
http://www.wijata.com/cgi/cgispec.html#4.0 \
https://www.ibm.com/docs/en/i/7.3?topic=information-environment-variables \
https://computer.howstuffworks.com/cgi.htm \
https://www.tutorialspoint.com/python/python_cgi_programming.htm \
https://perso.liris.cnrs.fr/lionel.medini/enseignement/M1IF03/Tutoriels/Tutoriel_CGI_SSI.pdf \
https://docs.python.org/3/library/cgi.html \
https://stuff.mit.edu/afs/sipb/machine/anxiety-closet/apachessl/apache_1.3.27/htdocs/manual/cgi_path.html.fr

## 📝 Notes

The **server** communicates with the **script** in two ways :
1. Environment variables
2. STDIN/STDOUT

Most of important HTTP headers for the called script are set in an environment of _meta-variables_ by the server. The rest, like the body, is sent to **STDIN** so the script process can read it with fd0.

The whole response from the **CGI** is sent to **STDOUT** so the server has to retrieve HTTP header, plus the optionnal body, from it.

Here is a list of which has to be implemented :

| Meta-Variable      | Data origin   | Notes                                      |
| ------------------ |:-------------:| ------------------------------------------|
| CONTENT_LENGHT     | Request   | The server MUST set this meta-variable if and only if the request is accompanied by a message body entity. The CONTENT_LENGTH value must reflect the length of the message-body |
| CONTENT_TYPE       | Request   | The server MUST set this meta-variable if an HTTP Content-Type field is present in the client request header. |
| GATEWAY_INTERFACE  | Static    | It MUST be set to the dialect of CGI being used by the server to communicate with the script. Example: CGI/1.1 |
| PATH_INFO          | Config    | Contains the additional path information as sent by the web browser. Example: /wizard. Path to the cgi |
| QUERY_STRING       | Request   | When information is sent using a method of GET, this variable contains the information in a query that follows the "?". The string is coded in the standard URL format of changing spaces to "+" and encoding special characters with "%xx" hexadecimal encoding. The CGI program must decode this information. |
| REQUEST_METHOD     | Request   | Contains the method (as specified with the METHOD attribute in an HTML form) that is used to send the request. Example: GET |
| REMOTE_ADDR        | Core      | Contains the IP address of the remote host (web browser) that is making the request, if available. _Coming from accept()_ - Example: 10.10.2.3 |
| SCRIPT_NAME        | Core      | A virtual path to the program being run. Use this for self-referring URLs Example: /cgi-bin/hello.pgm |
| SERVER_NAME        | Conf/Core | Contains the server host name or IP address of the server. Example: 10.9.8.7 |
| SERVER_PORT        | Core      | Contains the port number to which the client request was sent. |
| SERVER_PROTOCOL    | Static    | HTTP/1.1 |
| SERVER_SOFTWARE    | Static    | Webserv |