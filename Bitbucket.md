# SSH Keys
- Go to your account page [https://bitbucket.org/account](https://bitbucket.org/account)
- Add SSH Key
- Open Terminal and type
```
cat ~/.ssh/id_rsa.pub
```
- Copy the key and add it to bitbucket
- Open Terminal and type
```
ssh -Tv git@bitbucket.org
```
It will show "Authentication succeeded (publickey)."

## Authentication Agent
```
start-ssh-agent
ssh-add -l
```



# Resources
- [Bitbucket Add an SSH key to an account](https://confluence.atlassian.com/bitbucket/add-an-ssh-key-to-an-account-302811853.html)
- [Bitbucket Troubleshoot SSH Issues](https://confluence.atlassian.com/bitbucket/troubleshoot-ssh-issues-271943403.html) 

