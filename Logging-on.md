In a terminal window, use the following command to gain access to OrangeGrid: 

```
ssh {username}@its-og-loginX.syr.edu 
```

username is your SU username, and the X is whatever Research Computing tells you.  It's probably either 4 or 5, but could be a larger number depending when you are looking at this. 

---
Optional: 
I get really annoyed with remembering paths, so you may be interested in setting up an alias like I have.  To do this, do: 

```bash
vim ~/.zshrc
alias goOrangeGrid="ssh {username}@its-og-loginX.syr.edu"
```
press esc

```bash
:wq
```
You can either close and restart your terminal, or type `source ~/.zshrc` to make the change have an effect.  To login, you now can type:
```bash 
goOrangeGrid
```