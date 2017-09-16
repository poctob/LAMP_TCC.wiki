* FTP - File Transfer Protocol, one of the most commonly used protocols to transfer files. It is interactive and non-secured, unless used over SSL (FTPS).
* SFTP - SSH (Secure Shell) File Transfer Protocol, interactive and secure. Requires SSH to be present on client and server. 
* SCP - Secure Copy Protocol. Non-interactive and secure. Requires SSH to be present on client and server.

SCP command syntax:

Copying file to host:

```scp SourceFile user@host:directory/TargetFile```

Copying file from host:

```
scp user@host:directory/SourceFile TargetFile
scp -r user@host:directory/SourceFolder TargetFolder
```
