# Basic Firewall Configuration
sudo
## Task 1 --- Install the Firewall

Run:

    sudo apt install ufw

### Screenshot

![utc.passwd](images/installingpackage.png)

------------------------------------------------------------------------

## Task 2 --- Enable the Firewall

Run:

    sudo ufw enable

![utc.passwd](images/activateFirewall.png)
 

### Questions

1.  What message appears after enabling the firewall?
Firewall is active and enabled on system startup

2.  Why are firewalls important?
They proteck your data and also allow a safer place from hackers.

------------------------------------------------------------------------

## Task 3 --- Allow SSH Access

Run:

    sudo ufw allow ssh
    sudo ufw status

![utc.passwd](images/ssh.png)

(Add screenshot

### Questions

1.  What rule was added?
 v6
2.  Why must SSH be allowed?
To access and control your raspberry pi from another computer. 
### Reflection

Explain how firewalls help protect systems from unauthorised access.
It create a safe space or area  where the unauthorised people 
cannot access it . 

