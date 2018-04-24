# Releasable Products

## [Cautious Cudgel](v0-0-1_Cautious_Cudgel)

### NAME

	cautious_cudgel.py - Filter pcap files or networking interfaces for Common Industrial Protocol (CIP) traffic.

### SYNOPSIS

	cautious_cudgel.py -f PCAP_FILE
	cautious_cudgel.py -i INTERFACE_NAME

### BRIEF DESCRIPTION

Cautious Cudgel (CACU) will filter a pcap file or live interface for CIP traffic.  Specifically, CACU will filter for service request numbers 0x4d and 0x4e.  Specific data will only be displayed/updated when a new CIP sequence count is detected.
