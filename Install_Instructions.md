# INSTALL INSTRUCTIONS

## UBUNTU 16.04

* ```apt install tshark```
* ```pip3 install pyshark==0.3.6.2```
* ```chmod u+s /usr/bin/dumpcap```
* ```python cautious_cudgel.py```

## RASPBERRY PI

### Download the necessary files:
* ```apt-get download tshark```
* ```apt-get download libicu57```
* ```apt-get download icu-devtools```
* ```apt-get download libicu-dev```
* ```apt-get download libxml2```
* ```apt-get download libxml2-dev```
* ```apt-get download libxslt1-dev```
* ```pip3 install -d . pyshark==0.3.6.2```

### Install the necessary files:

**NOTE:** Order matters

1. ```sudo dpkg -i tshark_2.2.6+g32dac6a-2+deb9u2_armhf.deb```
1. ```sudo usermod -a -G wireshark pi```
1. ```sudo dpkg -i libicu57_57.1-6+deb9u2_armhf.deb```
1. ```sudo dpkg -i icu-devtools_57.1-6+deb9u2_armhf.deb```
1. ```sudo dpkg -i libicu-dev_57.1-6+deb9u2_armhf.deb```
1. ```sudo dpkg -i libxml2_2.9.4+dfsg1-2.2+deb9u2_armhf.deb```
1. ```sudo dpkg -i libxml2-dev_2.9.4+dfsg1-2.2+deb9u2_armhf.deb```
1. ```sudo dpkg -i libxslt1-dev_1.1.29-2.1_armhf.deb```
1. ```sudo pip3 install --use-wheel --no-index --find-links=. pyshark-0.3.6.2-py3-none-any.whl```

### Troubleshooting pyshark install failure:

**NOTE:** If pyshark fails to load using the above command then do each of these commands in this order

1. ```sudo pip3 uninstall pyshark```
1. ```sudo pip3 install --use-wheel --no-index --find-links=. trollius-1.0.4-py3-none-any.whl```
1. ```sudo pip3 install --use-wheel --no-index --find-links=. py-1.5.3-py2.py3-none-any.whl```
1. ```sudo pip3 install --use-wheel --no-index --find-links=. Logbook-1.3.3-cp35-cp35m-linux_armv7l.whl```
1. ```sudo pip3 install --use-wheel --no-index --find-links=. lxml-4.2.1-cp35-cp35m-linux_armv7l.whl```
1. ```sudo pip3 install --use-wheel --no-index --find-links=. pyshark-0.3.6.2-py3-none-any.whl```

### To execute Cautious_Cudgel 

```python3 cautious_cudgel.py```

**CREDITS:** Raspberry Pi install instructions provided by Phil Rankin.

