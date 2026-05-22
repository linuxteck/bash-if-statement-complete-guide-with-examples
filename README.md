# 🧠 Bash if Statement — Complete Guide with Examples (2026)

![Linux](https://img.shields.io/badge/Linux-Guide-blue)
![Level](https://img.shields.io/badge/Level-Beginner%20to%20Advanced-green)
![Updated](https://img.shields.io/badge/Updated-2026-orange)
![Focus](https://img.shields.io/badge/Focus-Bash%20Logic-important)

> Want your Bash scripts to think before they act?  
> The `if` statement is the core of decision-making in Linux shell scripting.

📖 **[Full Guide (syntax + conditions + real examples → linuxteck.com)](https://www.linuxteck.com/bash-if-statement-complete-guide-with-examples/?utm_source=github&utm_medium=repo&utm_campaign=bash-if-guide)**

---

## ⚡ 1-Minute Understanding

If you remember just this:

- `if` checks a condition  
- True → run commands  
- False → skip or run alternative logic  

💡 Almost every real Bash script uses `if`.

---

## 🖼️ Preview

> Conditional logic using Bash `if` statements

![Preview](https://raw.githubusercontent.com/linuxteck/bash-if-guide/main/if-preview.png)

---

## 🧠 Why This Guide Exists

Without conditions, scripts can’t react intelligently.  
The `if` statement enables automation decisions and dynamic workflows.

This guide helps you:
- Understand Bash conditional logic  
- Write smarter shell scripts  
- Handle real-world automation scenarios  

---

## 🔄 Basic Bash if Syntax

```bash
if [ condition ]; then
    # commands
fi
```

---

## 👉 Want full explanations, operators, and advanced examples?  
Read here:  
https://www.linuxteck.com/bash-if-statement-complete-guide-with-examples/?utm_source=github&utm_medium=repo

---

## 🚀 Simple Example (Copy-Paste Ready)

```bash
#!/bin/bash

num=10

if [ $num -gt 5 ]; then
    echo "Number is greater than 5"
fi
```

---

## 🧪 File Check Example

```bash
#!/bin/bash

if [ -f /etc/passwd ]; then
    echo "File exists"
fi
```

---

## 🔄 Common Conditional Operators

| Operator | Meaning |
|----------|--------|
| `-eq` | Equal |
| `-ne` | Not equal |
| `-gt` | Greater than |
| `-lt` | Less than |
| `-f` | File exists |
| `-d` | Directory exists |
| `-z` | String is empty |

---

## 🎯 Real-World Use Cases

```bash
# File existence checks
# Deployment validation
# User input validation
# Backup verification
# Service monitoring
```

---

## 🧪 Best Practices

```bash
# Quote variables safely
if [ "$name" = "linux" ]; then

# Use meaningful conditions
if [ -f config.txt ]; then

# Keep logic readable
```

---

## 🎯 Who Gets the Most Value

| You Are | Benefit |
|---------|--------|
| 🟢 Beginner | Learn scripting fundamentals |
| 🔵 Sysadmin | Automate system tasks |
| 🔴 DevOps Engineer | Build smarter pipelines |
| 🟡 Developer | Improve Bash scripting skills |

---

## 🔗 More LinuxTeck Guides You'll Want

> 📂 *Part of the **LinuxTeck Master Series** — practical Linux guides*

- ⚡ https://www.linuxteck.com/modern-linux-tools/
- 📊 https://www.linuxteck.com/linux-logging-best-practices/
- 🔐 https://www.linuxteck.com/uefi-secure-boot-linux/
- 🔤 https://www.linuxteck.com/sort-command-in-linux/
- 🔍 https://github.com/linuxteck?tab=repositories

---

## ✍️ About LinuxTeck

**https://www.linuxteck.com** publishes practical, real-world Linux guides — no fluff, no filler.  
If you're learning Bash scripting, these guides will save you hours.

⭐ Found this useful? Star this repo — it helps more learners discover it  
🔁 Share with your team — especially if they’re learning Linux scripting 😄  
👤 https://github.com/linuxteck

---

**Topics:** bash • if-statement • shell-scripting • linux • automation • scripting • devops • sysadmin • terminal • beginner
