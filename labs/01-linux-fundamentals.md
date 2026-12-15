# 01 - Linux Fundamentals

## Objective

Practice file, directory, user, group, process, and permission concepts on the lab machine.

## Exercises

```bash
pwd
ls -la
mkdir -p ~/recon-lab/evidence
cd ~/recon-lab
```

Create a sample file and inspect ownership and permissions:

```bash
printf 'authorized lab only\n' > evidence/notes.txt
ls -l evidence/notes.txt
stat evidence/notes.txt
```

Inspect users and groups:

```bash
id
getent passwd | head
getent group | head
```

Inspect processes:

```bash
ps aux
```

Change permissions for the lab exercise only:

```bash
chmod 640 evidence/notes.txt
ls -l evidence/notes.txt
```

## Deliverables

- Explain `rwx` permissions for owner, group, and others.
- Explain the difference between a file and a directory permission.
- Record one command output in `evidence/` with personal data removed.
