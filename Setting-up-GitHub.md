# Installing Git

<a href="https://git-scm.com/downloads" target="_blank">[Open in New Tab](https://git-scm.com/downloads)</a>

<a href="https://git-scm.com/downloads/win" target="_blank">Git - Download for Windows</a>

<a href="https://git-scm.com/downloads/mac" target="_blank">Git - Download for Mac</a>

<a href="https://git-scm.com/downloads/linux" target="_blank">Git - Download for Linux</a>
# Creating an account

**Create account at github.com**

1. In your terminal run commands:
```bash
git config --global user.name "YourName"
```

ex: 
     ```bash
    git config --global user.name "GriffinCorriher"
     ```

```bash
git config --global user.email "youremail@example.com"
```

ex: 
     ```bash
     git config --global user.email "griffincorriher@example.com"
     ```

**Create known_hosts file:**

```bash
ssh-keyscan github.com >> ~/.ssh/known_hosts
```

**Generate SSH key:**

```bash
ssh-keygen -t ed25519 –C "youremail@example.com"
```

**Copy key:**

```bash
cat ~/.ssh/id_ed25519.pub
```

**Add key to GitHub:**

	Settings > SSH and GPG keys.

---
Next: [Creating Repositories](https://github.com/griffincorriher/dsba-seminar/wiki/Creating-Repositories)