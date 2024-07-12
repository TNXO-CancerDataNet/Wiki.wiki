# Set up SSH Key
```bash
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"

```
Start the SSH agent in the background:
```bash
eval "$(ssh-agent -s)"
```


add key to SSH agent:
```bash
ssh-add ~/.ssh/id_rsa
```

display public key and add it on github (settings)
```bash
cat ~/.ssh/id_rsa.pub
```

# Add the implemented key to Gitlab
Copy public SSH key:
```bash
cat ~/.ssh/id_rsa.pub
```
Go to SSH keys on Gitlab and insert the key.
Test SSH connection to Gitlab.
```bash
ssh -T git@gitlab.com
```
Confirm fingerprint according to [GitLab SSH key fingerprints](https://docs.gitlab.com/ee/user/gitlab_com/#ssh-host-keys-fingerprints).
The command should prompt: `Welcome to GitLab, @your_username!`
