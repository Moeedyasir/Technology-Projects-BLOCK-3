# Exploring the CIA Triad

## Objective

Understand the **Confidentiality, Integrity and Availability (CIA)** principles using practical tasks on a Raspberry Pi.

---

# Part 1 – Confidentiality

1. Create a confidential file.

    ```bash
    nano secrets.txt
    ```

1. Write some confidential information.

1. Save the file.

1. Now restrict access:
    ```bash
    chmod 600 secrets.txt
    ```
1. Check permissions:
    ```bash
    ls -l secrets.txt
    ```

**Questions**
- Who can read this file?
codecompanions
- How does file permission protect confidentiality?
They control who can access, read modify or execute files on this computer. 
Only the authorizer can view sensitive information, prevent unauthorized people 
from accessing private data. 
## Part 2 – Integrity

1. Create a hash of the file.
    ```bash
    sha256sum secrets.txt
    ```
    _What does "hash" do?
Hash is the func that you use to input any words represents the 
text via sortcode.  
1. Save the output.

1. Modify the file.
    ```bash
    nano secrets.txt
    ```

1. Run the hash again.


** Questions**
- Did the hash change?
yes
- Why do security systems use hashing?
It gives a unique sortcode for every input that makes it even more 
secure. 

# Part 3 – Availability

1. Check system uptime:
    ```bash
    uptime
    ```

1. List running processes:
    ```bash
    top
    ```

**Questions**
- Why is system uptime important?
Its important because its a main measurement for availability. 
It is the whole point of a system. if its not reachable nothing else
about it matters Speed, Features and security.  

- What happens if a system is unavailable?
The bios will not load up and you can't access its files and folders. 

## Deliverables
Include:
- Screenshot of file permissions
![etc.passwd](images/screenshot.png)
- Screenshot of hash results
![etc.psswd](images/screenshot.png)
- Answers to questions
- Reflection
    >Explain how this activity demonstrated the CIA triad.

It's a cyber security model that protects the information 
and computer systems from unauthorized users. 

Confidentiality - File permission help prevent from unauthorized users from 
accessing private and confidential files and databases. 

Integrity - File permissions help prevent unauthrized users
from modifiying, del or changing important information. 

Availability - Ensuring authorized users have access and permissions to
access files and folders when needed. 
 
 



