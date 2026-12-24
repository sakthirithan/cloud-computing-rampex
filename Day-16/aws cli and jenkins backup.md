### 

| 1 | `sudo tar -czpf /tmp/jenkins-backup.tar.gz -C /var/lib/jenkins .` | Creates Jenkins backup |
| :---- | :---- | :---- |
| 2 | `ls -lh /tmp/jenkins-backup.tar.gz` | Checks backup file |
| 3 | `sudo apt install curl unzip -y` | Installs required packages |
| 4 | `curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"` | Downloads AWS CLI |
| 5 | `unzip awscliv2.zip` | Extracts AWS CLI installer |
| 6 | `sudo ./aws/install` | Installs AWS CLI |
| 7 | `aws --version` | Verifies installation |

### 
# Commands 
## c = Create  
## z = Zip/Compress 
## p = Permission
## f = Filename 
