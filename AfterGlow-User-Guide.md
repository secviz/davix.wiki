=== Purpose ===
 * Tool to convert CSV input to a DOT graph description. AfterGlow takes a configuration file that configures how the nodes and edges are represented in the DOT file. The DOT file can then be graphed via Graphviz.
 * In addition to the main tool, AfterGlow ships a set of tools to convert CSV data into data formats that can be used with other visualization tools.
 * Includes capper.pl script from Raffael Marty's book "Applied Security Visualization".
=== Links ===
 * Homepage http://afterglow.sourceforge.net/
 * Manual http://afterglow.sourceforge.net/manual.html
=== Important install locations ===
 * /usr/local/bin
 * /usr/local/share/afterglow
=== Example ===
 1. Open a console.
 2. First a CSV file of sniffed network traffic has to be generated using the command:
       tcpdump -vttttnneli eth0 | tcpdump2csv.pl "sip dip dport" > sniff.csv
 3. Open Firefox and do some extended surfing.
 4. Press Ctrl-C in the console window where tcpdump is running.
 5. To transform the CSV file to a GraphViz dot file execute:
       cat sniff.csv | afterglow.pl > sniff.dot
 6. To render the sniff.dot into a GIF file use the command:
       neato -Tpng -o sniff.png sniff.dot
 7. To view the result open GQview with command: gqview

: Insert Image :

__NOTOC__