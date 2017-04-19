SOCKS proxies (for example Tor and Tor Browser) can not be used for aria2 and persepolis . you must convert them to http proxy .
for this reason we suggest Privoxy.

## For GNU/Linux

### First install Privoxy
in ArchLinux:

```
    sudo pacman -S privoxy
```

in Ubuntu Mint Debian :

```
    sudo apt-get install privoxy
```

in Fedora:

```
    sudo dnf install privoxy
```

You can find your os specific installation command easily . Just Google it!

Next step! find your SOCKS proxy ip and port .

+ For Tor ip: 127.0.0.1  , port : 9050

+ For Tor Browser ip : 127.0.0.1 , port : 9150

Now we must configure privoxy!
open privoxy configuration file with an text editor(Root access needed)! for example for vim text editor , you must use this command.

```
    sudo vim /etc/privoxy/config
```

assume that you are using Tor and port and ip is 127.0.0.1 and 9050 , add this lines at the end of privoxy config file.
if you use another SOCKS proxies change port and ip numbers. 

```
forward-socks5 / 127.0.0.1:9050  .
forward-socks4a / 127.0.0.1:9050 .
forward-socks5t             /     127.0.0.1:9050 .
forward         192.168.*.*/     .
forward            10.*.*.*/     .
forward           127.*.*.*/     .
forward           localhost/     .
```

Now start Privoxy! for systemd (newer linux base os like arch and Fedora and ubuntu latest versions) use this code

```
    sudo systemctl start privoxy
```

now enable it in systemd

```
    sudo systemctl enable privoxy
```

for init system(older linux base os) use this code 
  
```
    sudo service privoxy restart
```

now you can use "ip : 127.0.0.1 ,  port : 8118" instead of "ip : 127.0.0.1 , port : 9050" in persepolis!
enjoy!


## For Windows

Download the last privoxy installer from [this link](http://www.silvester.org.uk/privoxy/Windows/3.0.26%20%28stable%29/privoxy_setup_3.0.26.exe) and run it.
after installation finished run privoxy.
from Options menu select "Edit Main Configuration" , privoxy will open its config file in text editor like notepad.
assume that you are using Tor and port and ip is 127.0.0.1 and 9050 , add this lines at the end of privoxy config file.  
if you use another SOCKS proxies change port and ip numbers :

```
forward-socks5 / 127.0.0.1:9050  .
forward-socks4a / 127.0.0.1:9050 .
forward-socks5t / 127.0.0.1:9050 .
forward         192.168.*.*/     .
forward            10.*.*.*/     .
forward           127.*.*.*/     .
forward           localhost/     .
```

It is recommanded to enable privoxy to run at startup from Privoxy options and restart windows after this configuration.
now you can use "ip : 127.0.0.1 , port : 8118" as http proxy in persepolis and  anywhere else.
