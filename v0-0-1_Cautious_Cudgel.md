## CAUTIOUS CUDGEL v0.0.1

### NAME

	cautious_cudgel.py - Filter pcap files or networking interfaces for Common Industrial Protocol (CIP) traffic.

### SYNOPSIS

```python cautious_cudgel.py -f PCAP_FILE```

-or-

```python cautious_cudgel.py -i INTERFACE_NAME```

### DESCRIPTION

Cautious Cudgel (CACU) will filter a pcap file or live interface for CIP traffic.  Specifically, CACU will filter for service request numbers 0x4d and 0x4e.  Specific data will only be displayed/updated when a new CIP sequence count is detected.

The pyshark module is used to parse CIP packets.  It is a wrapper around tshark and uses Wireshark dissectors to parse packets.  Version 0.3.6.2 of pyshark was used and is available [here](https://pypi.org/project/pyshark/0.3.6.2/).

The curses module is used to display and update information to a single screen.  A section has been dedicated at the top to 0x4d updates and, below that, another section is dedicated to 0x4e updates.  The bottom of the screen will display the pcap filename being parsed (if -f was used), a prompt to inform the user how to stop the capture and exit, and the total number of packets processed at any given time.  The number of packets processed will not include packets that were filtered out.

### INSTALLATION

View the installation wiki [here](Install_Instructions).

### EXAMPLE

#### Example #1

```$ python cautious_cudgel.py -f pcaps/acdc\ packets/acdc_main.pcapng```

```
  0x0000004d
  Session Handle - 0x00180001
  Connection ID - 0xffe74050
  Sequence Counter - 0x0000001f

  0x0000004e
  Session Handle - 0x00180001
  Connection ID - 0xffe74035
  Sequence Counter - 0x00000e78
[...snip...]
  Parsing file: acdc_main.pcapng
  Press [Enter] to stop parsing and [Enter] again to exit
  Processed 20 packets
```


#### Example #2

