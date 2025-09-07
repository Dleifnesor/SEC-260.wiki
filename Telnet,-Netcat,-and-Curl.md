Telnet HTTP Request

<img width="632" height="489" alt="image" src="https://github.com/user-attachments/assets/02305fab-efa1-41d2-aedb-48d638e1a246" />

DNF install telnet
Syntax for telnet is easy: telnet ipaddress portnumber
After hitting enter, you have to manually write the HTTP request start line
See the GET request line
NC HTTP Request

<img width="937" height="363" alt="image" src="https://github.com/user-attachments/assets/f8f63cf1-7f29-443e-99b2-8b3ac7a8ed7d" />


Figuring out the Netcat command syntax was more difficult since you have to fit everything onto one line. Utilizing the below link, I was able to forward the start line with the HEAD specification (enumerating through the headers only) with the pipeline symbol to the netcat command.
Resource: [How do I interactively type \r\n-terminated query in netcat? - Super User](https://superuser.com/questions/942217/how-do-i-interactively-type-r-n-terminated-query-in-netcat)
CURL HTTP Request

<img width="576" height="264" alt="image" src="https://github.com/user-attachments/assets/af482c93-121c-4244-8d8c-366508f80808" />


