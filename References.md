### References  
RPi GPIO, IR:  
<a href="https://github.com/Lime-Parallelogram/IR-Code-Referencer">Lime-Parallelogram</a> (github with link to youtube)  
<a href="https://fishandwhistle.net/post/2016/raspberry-pi-pure-python-infrared-remote-control/">fishandwhistle (2016 blog)</a>  
<a href="https://blog.bschwind.com/2016/05/29/sending-infrared-commands-from-a-raspberry-pi-without-lirc/">bschwind (2016 blog)</a>  
RPi pigpio:  
<a href="http://abyz.me.uk/rpi/pigpio/examples.html#Python%20code">pigpio - Python examples</a> see: ```ir_hasher.py``` - it does not decode bits of the message, but it helped with <a href="http://abyz.me.uk/rpi/pigpio/python.html#callback">callback</a> and <a href="http://abyz.me.uk/rpi/pigpio/python.html#set_watchdog">watchdog</a> reuse.

IR frame format info:  
<a href="http://winlirc.sourceforge.net/technicaldetails.html">winlirc - technical details</a>   
<a href="https://techdocs.altium.com/display/FPGA/NEC+Infrared+Transmission+Protocol">NEC Infrared Transmission Protocol</a>  
<a href="http://read.pudn.com/downloads157/sourcecode/embed/701593/docs/IR%20Formats%202.PDF">IR Formats 2nd part (PDF)</a>  
<a href="https://www.sbprojects.net/knowledge/ir/nec.php">SB-Projects - IR - NEC Protocol</a>  
<a href="https://www.youtube.com/watch?v=BUvFGTxZBG8">EEVblog #506 - IR Remote Control Arduino Protocol Tutorial</a>  

LIRC info:
<a href="https://github.com/IRNAS/ir_rpi_link">IRNAS Infrared Raspberry Pi link</a>  