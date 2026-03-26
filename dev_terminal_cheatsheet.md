# 🧠 Developer Terminal Cheat Sheet (Mac)

------------------------------------------------------------------------

# 🖥️ iTerm2 / Terminal

## Navigation

- `Ctrl + A` → start of line
- `Ctrl + E` → end of line
- `Option + ←` → move one word left
- `Option + →` → move one word right
- `Ctrl + W` → delete previous word
- `Ctrl + U` → delete everything to the left
- `Ctrl + K` → delete everything to the right

---

## History

- `↑` / `↓` → browse history
- `Ctrl + R` → search in command history
- `Ctrl + G` → exit search

## Tabs

- `Cmd + T` → new tab
- `Cmd + W` → close tab
- `Cmd + 1..9` → switch tab

---

## Split panes

- `Cmd + D` → vertical split
- `Cmd + Shift + D` → horizontal split
- `Cmd + Option + Arrow` → switch pane

---

## Process control

- `Ctrl + C` → stop process
- `Ctrl + D` → exit shell
- `Ctrl + Z` → suspend process
- `Ctrl + L` → clear terminal

---

## Autocomplete

- `Tab` → autocomplete command/file
- `Tab Tab` → show suggestions

---

## Most useful shortcuts

- `Ctrl + R` → search command history
- `Option + ← / →` → jump between words
- `Ctrl + A` → start of line
- `Ctrl + E` → end of line
- `Ctrl + W` → delete word
- `Ctrl + L` → clear screen

------------------------------------------------------------------------

# 🌿 Git

## Daily commands

``` bash
git status
git add .
git commit -m "msg"
git push
git pull
```

## Useful shortcuts / aliases (recommended)

``` bash
alias gs="git status"
alias ga="git add ."
alias gc="git commit -m"
alias gp="git push"
alias gl="git pull"
```

## Navigation

``` bash
git log --oneline --graph
git diff
git checkout -b branch-name
```

------------------------------------------------------------------------

# ☸️ kubectl

## Basics

``` bash
kubectl get pods
kubectl get svc
kubectl get all
```

## Namespaces

``` bash
kubectl get pods -n qa
kubectl config set-context --current --namespace=qa
```

## Debugging

``` bash
kubectl logs <pod>
kubectl logs -f <pod>
kubectl describe pod <pod>
kubectl exec -it <pod> -- bash
```

## Power tips

``` bash
kubectl get pods -o wide
kubectl top pods
kubectl get events --sort-by=.metadata.creationTimestamp
```

------------------------------------------------------------------------

# 🔎 grep / search

## Basics

``` bash
grep "text" file.txt
grep -r "text" .
```

## Useful flags

``` bash
grep -i "text" file        # case insensitive
grep -n "text" file        # show line numbers
grep -r "text" .           # recursive
grep -v "text" file        # exclude
```

## Real usage

``` bash
kubectl logs pod | grep error
ps aux | grep node
cat file.log | grep FAIL
```

# Vim

Otevři:

- vim ~/.vimrc

``` bash
set clipboard=unnamedplus
set clipboard=unnamed
syntax on
set mouse=a
```

## Navigation

- h j k l → move cursor
- gg → start of file
- G → end of file

## Copy / Paste

- v → start visual selection
- y → copy (yank)
- p → paste

## Copy lines

- yy → copy line
- 5yy → copy 5 lines

## Copy to macOS clipboard

- "+y → copy selection to macOS clipboard
- "+yy → copy line to macOS clipboard

## Useful

- Esc → return to normal mode
- Ctrl + L → redraw screen


------------------------------------------------------------------------

# ⭐ Most Used Commands (Quick Recall)

``` bash
Ctrl + R        # history search
Option + ← →    # jump words
kubectl logs    # debug
git status      # repo state
grep -r         # search
```
