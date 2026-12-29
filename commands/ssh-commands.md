# SSH commands used in this lab

Replace `<public-dns>` with your instance's public DNS (or public IPv4) from
the EC2 console **Connect → SSH client** tab. Keep that address private.
Example key file name: `sanjay-ssh-key.pem`.

## Method 1 — CMD (Windows Command Prompt)

```bat
cd Downloads
ssh -i "sanjay-ssh-key.pem" ec2-user@<public-dns>
```

First connection: check the host key fingerprint, then type `yes`.

On the server:

```bash
whoami
mkdir lab1
ls
exit
```

## Method 2 — Git Bash

```bash
cd ~/Downloads
ssh -i "sanjay-ssh-key.pem" ec2-user@<public-dns>
```

Same command as CMD. No fingerprint prompt if CMD already added the server
to `known_hosts` on this PC.

On the server:

```bash
ls          # lab1 is already here — same server
mkdir lab2
ls          # lab1  lab2
exit
```

## Method 3 — MobaXterm (GUI, no typed command)

1. **Session → SSH**
2. **Remote host:** your instance public IP / DNS
3. **Specify username:** `ec2-user` · **Port:** `22`
4. **Advanced SSH settings → Use private key:** select
   `sanjay-ssh-key.pem` (no `.ppk` conversion needed)
5. Click **OK**, accept the host key if asked

On the server:

```bash
ls          # lab1  lab2 — also visible in the SFTP pane
mkdir lab3
ls          # lab1  lab2  lab3
exit
```

## Useful checks

```bash
pwd                     # where am I on the server?
ls -la                  # list files with details
history                 # commands used in this session
```

## Troubleshooting

| Problem | Likely cause |
| --- | --- |
| `no such file` for the key | Wrong folder — `cd` to where the `.pem` is, or use its full path |
| `Permission denied (publickey)` | Wrong username (Amazon Linux = `ec2-user`) or wrong key file |
| Connection timed out | Security group does not allow port 22 from your current IP |
| Host key changed warning | Stop and verify — the server identity changed |
| Key permissions error | Restrict the `.pem` file so only you can read it |
