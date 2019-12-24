# Welcome to the SockNet wiki!

SockNet is simple and tiny socket wrapper for C++

# Programing with SockNet
## if you use socket directory...
Write 2 programs.
- One is client program which sends numbers (0 to 10) to server program.
- Another is server program which send data that client sent.

#### Client Program
```
#include <sys/types.h>
#include <sys/socket.h>
#include <netinet/in.h>
#include <arpa/inet.h>
#include <unistd.h>
#include <iostream>

#define BUFFER_SIZE 1024
#define PORT_NUMBER 1234
#define ADDRESS  "127.0.0.1"
#define DATA_SIZE 10
#define CONNECT_TIMES 10

using std::cerr;
using std::endl;

int main ()
{
  int sockfd;
  struct sockaddr_in addr;

  if ((sockfd = socket (AF_INET, SOCK_STREAM, 0)) < 0)
    {
      cerr << "socket Error" << endl;
    }

  addr.sin_family = AF_INET;
  addr.sin_port = htons (PORT_NUMBER); // convert to network bytes order
  addr.sin_addr.s_addr = inet_addr (ADDRESS); // convert to network bytes order

  connect (sockfd, (struct sockaddr *) &addr, sizeof ( struct sockaddr_in));

  // data sending
  char send_string[DATA_SIZE];
  char receive_string[DATA_SIZE];
  for (int i = 0; i < CONNECT_TIMES; i++)
    {
      sprintf (send_string, "%d", i);
      cerr << "send:" << i << endl;

      if (send (sockfd, send_string, sizeof (send_string), 0) < 0)
        {
          cerr << "send" << endl;
        }
      else
        {
          recv (sockfd, receive_string, sizeof (receive_string), 0);
          cerr << "receive:" << receive_string << endl;
        }
      sleep (1);
    }

  close (sockfd);

  return 0;
}
```

#### Server Program

```
#include <string.h>
#include <sys/types.h>
#include <sys/socket.h>
#include <netinet/in.h>
#include <unistd.h>
#include <iostream>

#define BUFFER_SIZE 1024
#define PORT_NUMBER 1234

using std::cerr;
using std::endl;

int main ()
{
  int sockfd;
  int client_sockfd;
  struct sockaddr_in addr;
  socklen_t len = sizeof ( struct sockaddr_in);
  struct sockaddr_in from_addr;

  char buf[BUFFER_SIZE];
  memset (buf, 0, sizeof ( buf));

  if ((sockfd = socket (AF_INET, SOCK_STREAM, 0)) < 0)
    {
      cerr << "socket Error" << endl;
    }

  addr.sin_family = AF_INET; // IPv4
  addr.sin_port = htons (PORT_NUMBER); // convert to network bytes order
  addr.sin_addr.s_addr = INADDR_ANY; // Any address

  if (bind (sockfd, (struct sockaddr *) &addr, sizeof ( addr)) < 0)
    {
      cerr << "bind Error" << endl;
    }

  if (listen (sockfd, SOMAXCONN) < 0)
    {
      cerr << "listen Error" << endl;
    }

  if ((client_sockfd = accept (sockfd, (struct sockaddr *) &from_addr, &len)) < 0)
    {
      cerr << "accept" << endl;
    }

  int recv_size;
  while (1)
    {
      recv_size = recv (client_sockfd, buf, sizeof (buf), 0);

      if (recv_size == 0)
        {
          break;
        }
      else if (recv_size == -1)
        {
          cerr << "recv Error" << endl;
        }
      else
        {
          cerr << "receive:" << buf << endl;
          sleep (1);

          // send message
          cerr << "send:" << buf << endl;
          write (client_sockfd, buf, recv_size);
        }
    }

  close (client_sockfd);
  close (sockfd);

  return 0;
}
```

## if you use SockNet
Both of Server and Client program.

```
#include <iostream>
#include <string>
#include <unistd.h>

#include <SockNet/Server.hpp>
#include <SockNet/Client.hpp>

using std::string;
using std::cerr;
using std::endl;
using sockNet::Server;
using sockNet::Client;
using sockNet::EndPoint;

#define BUFFER_SIZE 1024

int server();

int client();


int main(int argc, char *argv[])
{
    if (argc != 2)
    {
        cerr << "please select mode. server or client" << endl;
        exit(0);
    }

    string mode;
    mode = argv[1];

    if (mode == "server")
        server();
    else if (mode == "client")
        client();
    else
        cerr << "not exist such a mode " << mode << endl;

    return 0;
}

int server()
{
    Server server(1234);
    EndPoint endPoint = server.listen();

    while (true)
    {
        auto message = endPoint.receive(BUFFER_SIZE);
        if (!endPoint.isConnecting())
            break;
        cerr << "receive :: " << message << endl;

        endPoint.send(message);
        cerr << "send :: " << message << endl;
    }

    endPoint.terminate();
    server.terminate();
    return 0;
}

int client()
{
    string address = "127.0.0.1";
    Client client(address, 1234);
    client.connect();

    string message;
    for (int i = 0; i < 10; i++)
    {
        message = std::to_string(i);
        cerr << "send : " << i << endl;
        client.send(message);
        message = client.receive(BUFFER_SIZE);
        cerr << "receive : " << message << endl;
        sleep(1);
    }

    client.terminate();
    return 0;
}
```


