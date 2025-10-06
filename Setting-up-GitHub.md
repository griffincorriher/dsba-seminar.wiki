# Installing Git

[https://git-scm.com/downloads](https://git-scm.com/downloads)

[Git - Download for Windows](https://git-scm.com/downloads/windows)

[Git - Download for Mac](https://git-scm.com/downloads/mac)

[Git - Download for Linux](https://git-scm.com/downloads/linux)

# Creating an account

**Create account at github.com**

1. In your terminal run commands:
```bash
git config --global user.name "YourName“
```

ex: 
     ```bash
    git config --global user.name “Griffin Corriher“
     ```

```bash
git config --global user.email youremail@example.com
```

ex: 
     ```bash
     git config --global user.email “griffincorriher@example.com"
     ```

**Generate SSH key:**

```bash
ssh-keygen -t rsa -b 4096 –C "youremail@example.com"
```

**Copy key:**

```bash
cat ~/.ssh/id_rsa.pub
```

**Add key to GitHub:**

	Settings > SSH and GPG keys.

---
Next: [Creating Repositories](https://github.com/griffincorriher/dsba-seminar/wiki/Creating-Repositories)