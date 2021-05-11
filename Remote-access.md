### Generate ssh-key
ssh-keygen
### Copy ssh-key to remote machine
ssh-copy-id user@remote_ip
### Executing a command on a remote machine via ssh
ssh user@remote_ip command \
ssh user@remote_ip 'command1; command2' \
ssh user@remote_ip 'bash -s' < script.sh