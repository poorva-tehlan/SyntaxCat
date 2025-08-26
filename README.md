# SyntaxCat

A lightweight **Python syntax highlighter** written in **Bash**, inspired by the UNIX `cat` command.  
It enhances code readability and debugging by adding **color-coded output** directly in the terminal.

---

## Features:
- Extends the functionality of the traditional `cat` tool with **colored syntax highlighting**.
- Uses **lexical analysis + regular expressions** for accurate token parsing.
- Fast execution time (~0.5s) for typical files.
- Improves **code analysis efficiency by 20%** compared to plain text reading.
- Prints a cute little **ASCII cat** at the end for a fun touch! 

---

## Tech Stack:
- **Languages**: Bash, Python (for test cases)
- **Concepts**: Lexical Analysis, Regular Expressions
- **Platform**: Linux / UNIX environments

---

## Installation:
```bash
# clone the repo
git clone https://github.com/your-username/syntaxcat.git
cd syntaxcat
# make the script executable:
chmod +x syntaxcat.sh 
# (optional) add it to your path:
sudo mv syntax-cat.sh /usr/local/bin/syntaxcat
```

## Usage:
```bash
./syntax-cat.sh ~/example.py
# if added to path:
syntaxcat ~/example.py
```