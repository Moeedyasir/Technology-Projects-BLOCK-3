# Detecting Suspicious Activity

## Objective

Learn about **detective security controls**.

---

## Step 1 – View authentication logs

```bash
sudo cat /var/log/auth.log
```

## Step 2 – Search for login attempts
```bash
grep "Failed password" /var/log/auth.log
```

## Step 3 – View recent logins
```bash
last
```

## Questions
- What information appears in authentication logs?
Authentication logs records that who tried to log in, from where, how and what did they do. 
Event types - Login, Logout, failed login, password change, MFA challenge, session timeout, 
account lockout.
Outcomes - success or failure, often with a reason code(wrong password, expired account, user not found)
 
- Why are logs important in cybersecurity?
They can detect that who has tried to log on and from where. Protects your pc from danger. 
Monitor user act, Investigate security incidents, Reveal unusual behavior, errors and possible vulnerabilities in the sys. Tells how the attack took placed. Logs provide a record of events that can be used during a security investigations.  
- What might indicate suspicious activity?
Repeated failed login attempts, Unknown Ip addresses, Unusual login times, Unauthorized access, unexpected account creation, unusual network traffic, unexpected software installation, changes to file permissions (Attempt to access restrict account creation).

## Deliverables
Include screenshots of:
- authentication logs
![utc.passwd](images/Screenshot4.png)
- failed login search results
![utc.passwd](images/Screenshot5.png)