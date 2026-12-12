Introduction to the Cisco IOS CLI

**What is a CLI?**
CLI (Command Line Interface)
The interface you use to configure cisco devices.

Also something called a GUI. A graphical user interface.


**How to connect to a Cisco device?**
You need to connect to a console port. There are two options on a switch:
- USB Mini B.
- Rollover cable

**How to access the console once connected your device?**

You need to use a terminal emulator. A popular example is **PuTTy** 

Select Serial > Open and the CLI should open. If you want to edit the configuration of the CLI  you simply click on serial in the left hierarchy.

Data bits: For each 8 data bits 

Stop bits: 1 stop bit is sent to mark the end of the 8 bits.

Default Cisco Console Port settings:
9600 bits per/s



**Cisco IOS CLI:**
![375](../Images/Pasted%20image%2020261111124545.png)

**User Exec Mode** (>)
When you first login you will be in something called **User EXEC Mode** indicated by "hostname>"
- The mode is very limited
- Can be used to look at some things but can't make any changes to the configuration
- AKA as User Mode
![371](../Images/Pasted%20image%2020261111124950.png)

**Privileged EXEC Mode** (#)
By typing the command "enable" you can place yourself in privileged EXEC mode

- Provides complete access to view the devices config, restart the device. 
- Cannot change the config but can change the time on the device and save the configuration file. 
![425](../Images/Pasted%20image%2020261111125029.png)

Just like most CLI's pressing tab will complete the half typed command. Will save you a lot of typing when entering a lot of commands.

? MARK will also list all possible commands and you can filter with the starting letters of a command with a ? mark after.

**Global Configuration Mode:** (config)#
To enter global config mode type in "configure terminal"

**Note:** You do not need to type the entire command. Something like the "conf t" will work just as well and save a bit of time on top.

**Enable Password**
We don't just want anyone looking or changing the configuration as that would be a security risk.

Instead we need to enable a password using the following command:

```
enable password CCNA
```

- Passwords are case sensitive.

**Running Config / Startup Config**
Two separate config files kept on the device at once.

Running Config = the current active config file on the device. As you enter commands in the CLI, you edit the active configuration. 

Startup Config = the configuration file that is loaded upon restart of the device

```
do show running-config

do show startup-config
```

**Saving the running configuration**

There are three ways to save the running configuration to the startup configuration.

```
write

write memory 

copy running-config starup-config
```


**Service Password-Encryption**

You must enter global configuration mode:
``
```
service password-encryptption
```

- Uses type 7 encryption
- Not very secure, however there is a stronger option 


**Enable Secret**

```
enable secret <password>

do sh run
```

Uses type 5 MD5 encryption. Use this instead of the other as it is more secure.


### Quiz

![592](../Images/Pasted%20image%2020261111210227.png)

a) Rollover Cable

![574](../Images/Pasted%20image%2020261111210800.png)

c) Caps Lock

