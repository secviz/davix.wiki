=== Purpose
 * Captures and analyze network transaction information.
=== Links
 * Homepage http://qosient.com/argus/
 * Manual http://qosient.com/argus/manuals.htm
=== Important install locations
 * /etc/argus.conf
 * /etc/rc.d/rc.argus
 * /usr/local/bin
 * /usr/local/sbin
 * /usr/local/share/afterglow
=== Log directory
 * /var/log/argus
=== Example
 * Open a console.
 * To start the ARGUS daemon execute the command:
      sh /etc/rc.d/rc.argus start
 * For live monitoring use the following command to connect to the daemon:
      ra -S 127.0.0.1
 * Generate some traffic with Firefox to get log entries.
 * To stop the ARGUS daemon execute the command:
      sh /etc/rc.d/rc.argus stop