The goal here is to make the code robust, integrate it with the OS logging system, and capture the final demo.

Step 8: Graceful Shutdown (Signal Handling)
Right now, if the Pi shuts down, Linux just ruthlessly murders your C program, which can leave network ports hanging open.

In your C code, #include <signal.h>.

Create a global flag: volatile int keep_running = 1;

Write a signal handler function that catches SIGTERM and SIGINT, and when triggered, sets keep_running = 0;.

Change your main accept loop from while(1) to while(keep_running).

Now, when the loop breaks, your code proceeds to standard close(socket_fd); cleanup functions before naturally returning 0.

Step 9: Syslog Integration
Embedded devices don't have screens attached to see printf output. You need to route your logs to the system.

In your C code, #include <syslog.h>.

At the start of main(), call openlog("StandaloneServer", LOG_PID | LOG_CONS, LOG_USER);.

Replace all your printf("Client connected\n"); statements with syslog(LOG_INFO, "Client connected");.

Replace error prints with syslog(LOG_ERR, "Socket failed to bind");.

Test it by pushing the new code to the Pi (via SCP), triggering a connection, and running cat /var/log/messages on the Pi to see your custom logs natively mixed in with the kernel logs.

Step 10: Final Image Generation & Demo

Ensure all your finalized C code is saved in your local package directory.

Run make clean and make one last time to generate the absolute final .img file.

Flash it to the SD card.

The Demo: Record a video showing you plugging power into the Pi. Show your host machine pinging the Pi to prove it booted. Run your client test script to prove the server auto-started and is accepting connections. Finally, SSH in and cat /var/log/messages to show the syslog events.