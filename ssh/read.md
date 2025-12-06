# Check permission SSH
```cmd
sudo cat /etc/ssh/sshd_config | grep -E "PasswordAuthentication|PubkeyAuthentication|PermitRootLogin"
```
![alt text](image.png)

# Allow new rule SSH

```cmd
sudo nano /etc/ssh/sshd_config
```

# Check logs of SSH

```cmd
sudo tail -f /var/log/auth.log
```


```cmd
# Đếm SSH connections hiện tại
who | wc -l

# Chi tiết connections
who

# Check SSH processes
ps aux | grep sshd

# Check listening status
sudo ss -tlnp | grep :22
```