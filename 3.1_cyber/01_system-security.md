# Exploring Your System's Security

## Task 1 --- List System Users

Run:

    cat /etc/passwd

### Screenshot

![/etc.passwd](images/screenshot1.png)

### Questions

1.  How many users exist on the system?
37 
2.  Which accounts appear to be system accounts?
32
3.  Why do operating systems create system accounts?
To run background servcies and processes securely.
### Reflection

Explain why understanding system users is important for cybersecurity.
They help protect the system from unauthorized attacks and access. Some include important files, only accounts
with correct permissions can modify sensitive system files. If a services gets hacked then the attacker may only
gain access to that services restricted accounts rather then the entire block. Different services uses different
accounts. The root accounts control over the entire linux. running everyday services with restricted accounts
reduces the risk to serious damage.


## Task 2 --- Inspect Running Processes

Run:

    ps aux

### Screenshot

![/etc.passwd](images/screenshot2.png)

### Questions

1.  Which processes are running as `root`?
Processes running as root are processes that have admin privilages acts as the administrator. They can access
and modify important system resources e.g; systemmd files inside the root user. 
2.  Why can processes running as root be dangerous 
Process running as root can be dangeroud because root has full admin permissions over linux os. There are 5 main risks:
Full system access, Security attacks, Delete important files, install melicious software, accessing sensitive information. 
3.  What could happen if a malicious program ran with root privileges?
Running a hacker software as root can access the entire file system on the os. 
### Reflection

What did you learn about system processes and security?
That system processes are programs running in the background of the system, helps computer to perform important tasks such
as managing memory, running applications and controlling hardware. Linux create special acc in linuk to access system services
and process without needing to access the root account wich performs everything. Root is a admin account. We can see the
users of the system by enetring a command inside the terminal. We also check which pocessors are running as root. If malware 
runs with root privliages, it could steal information, delete files, install unwanted software or damage the entire system. 
Linuk has differnt users that performs different services. 
## Task 3 --- Identify Open Network Ports

Run:

    ss -tuln

### Screenshot

![/etc.passwd](images/screenshot3.png)

### Questions

1.  Which ports are open?
tcp, udp
2.  Which services appear to be listening?
tcp
3.  Why might open ports represent a security risk?
They can be vulnerable to hackers, because of more access points. 
### Reflection

Explain the relationship between open ports and potential attack
surfaces.
open ports give hackers a way to enter the system
