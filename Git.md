# Push

## Several Repos

```
git remote add all git@github.com:linux4sam/egt.git
git remote set-url --add --push all git@github.com:linux4sam/egt.git
git remote set-url --add --push all ssh://git@xxx.com/linux4sam/egt.git
git remote -v
git push all master
```

# Patchwork

Apply a single patch and add signed-off-by tag to it

```
git-pw patch apply 42 --signoff --no-deps
```
