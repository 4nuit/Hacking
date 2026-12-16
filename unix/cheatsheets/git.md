
# Git credentials

- https://git-scm.com/docs/gitcredentials.html
- https://docs.gitlab.com/user/profile/personal_access_tokens/

## Identity

```bash
git config --global user.name "Anonymous"
git config --global user.email "anonymous@example.com"

cd ~/work
git config --local user.name
git config --local user.email
``` 

## Custom credential helper (token stored in file)

Useful for GitLab HTTPS authentication without putting
the token in Git commands or shell history.

### 1. Store token

```bash
chmod 600 ~/.ssh/token
```
### 2. Create credential helper

```bash
echo -ne '
#!/bin/sh
case "$1" in
    get)
        echo "username=$USER"
        echo "password=$(cat ~/.ssh/token)"
        echo
        ;;
esac' > ~/.git-credential-token

chmod 700 ~/.git-credential-token
```
### 3. Configure Git

```bash
git config --global \
  credential.https://gitlab.example.com.helper \
  '!~/.git-credential-token'
```
### 4. Use normally

```bash
git clone https://gitlab.example.com/group/project.git
git pull
git push
```

## Keep changes before merging

```bash
git status
git stash push -u -m "before pulling"
git pull

git stash list
git stash show --stat --include-untracked 'stash@{0}'

# Roll back
git stash pop

# Keep only stash
git stash apply
```