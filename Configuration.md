# Bind ctrl to caps lock

```
sudo vi /etc/default/keyboard
XKBOPTIONS="ctrl:nocaps"
sudo dpkg-reconfigure keyboard-configuration
```
