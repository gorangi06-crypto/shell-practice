# Shell cheat sheet
My notes from learning the Linux shell in WSL Ubuntu.

## Moving around and looking
- `pwd` : shows which folder I am in
- `ls` : lists the files in the folder
- `ls -lh` : long list with details and readable sizes (l then h)
- `cd folder` : go into a folder
- `cd ..` : go one folder up
- `cd ~` : go to my home folder
- `mkdir name` : make a new folder
- `touch file` : creates a new empty file

## Files
- `cat file` : shows everything inside a file
- `cat > file` : creates a file from what I type, save with Ctrl+D (it replaces the old content)
- `cp a b` : copies file a to the name b
- `mv a b` : renames or moves file a to b
- `rm file` : deletes a file, with no undo
- `head -n 2 file` : shows the first 2 lines
- `tail -n 2 file` : shows the last 2 lines
- `echo "text"` : prints the text, and with > or >> it writes it into a file
- `wc -l file` : counts the lines in a file
- `echo text` : prints text on the screen

## Searching and counting
- `grep "text" file` : shows lines that contain the text
- `grep -c "text" file` : counts the matching lines
- `grep -v "text" file` : shows lines that do not match
- `grep -i "text" file` : ignores upper or lower case
- `wc -l file` : counts the lines
- `sort file` : puts lines in order
- `cut -d ' ' -f 2 file` : splits each line at spaces and keeps the 2nd part
- `uniq -c` : merges identical neighbouring lines and counts them (needs sort before it)
- `sed -i '5d' file` : deletes line 5 inside the file itself (no undo, so check first)

## Symbols
- `|` : pipe, passes the output of one command to the next
- `>` : sends output into a file and replaces it
- `>>` : adds output at the end of a file
- `*` : stands for any characters, like `*.fasta`
- `?` : stands for exactly one character
- `">"` : always put quotes around it so the shell does not treat it as a redirect

## One-liners
- `grep -c ">" seqs.fasta` : counts the FASTA records
- `grep ">" seqs.fasta` : lists the headers
- `cut -d ' ' -f 2 headers.txt | sort | uniq -c` : counts each organism

## Setup commands (5 Dec)
- `curl` : downloads or fetches something from a web address
- `git config --list` : shows my Git settings (name, email)
- `ssh-keygen` : makes an SSH key pair
- `ssh -T git@github.com` : tests the connection to GitHub
- `bash script.sh` : runs a script file
- `code .` : opens the current folder in VS Code

## Git (names only, we practise these on Wed)
- `git add` : working tree to staging
- `git commit` : staging to local history
- `git push` : local to GitHub
- `git pull` : GitHub to my computer