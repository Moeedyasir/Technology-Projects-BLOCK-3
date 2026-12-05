# Understanding File Permissions

## Task 1 --- Create a File

Run:

    touch secret.txt
    ls -l secret.txt

### Screenshot

![/etc.passwd](images/screenshot4.png)

### Questions

1.  Who owns the file?
moeed
2.  What are the default permissions?
read only for others and read, write only for Owners 
### Reflection

Why is file ownership important in Linux systems?
Helps to protect sensitive information, prevent unauthorized access and maintain system security. 
------------------------------------------------------------------------

## Task 2 --- Restrict File Permissions

Run:

    chmod 600 secret.txt
    ls -l secret.txt

### Screenshot

![etc.passwd](images/screenshot5.png)

### Questions

1.  Who can read the file now?
Owner only
2.  Who cannot access it?
Others

------------------------------------------------------------------------

## Task 3 --- Open Permissions (Security Risk)

Run:

    chmod 777 secret.txt
    ls -l secret.txt

### Screenshot

![etc.passwd](/images/screenshot6.png)
### Questions

1.  Who can access the file now?
Both the owner and the group can now read, write and execute the file
2.  Why might this configuration be dangerous?
- Anyone can read it and write it. 
- Anyone can modify it and delete it. 
- Unnecessary execute permission