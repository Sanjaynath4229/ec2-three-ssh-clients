# One EC2 Server, Three SSH Clients

A hands-on AWS lab by **Sanjay Nath** — launch one Amazon Linux 2023 instance
and log in three different ways from Windows, using the same key pair.

| Method | Client | How you connect | Marker folder |
| --- | --- | --- | --- |
| 1 | CMD | Typed `ssh` command (OpenSSH built into Windows) | `lab1` |
| 2 | Git Bash | The exact same `ssh` command in a Bash shell | `lab2` |
| 3 | MobaXterm | GUI SSH session form + SFTP file browser | `lab3` |

The folders prove it is one server: Git Bash sees `lab1` created from CMD, and
MobaXterm's SFTP pane shows `lab1` and `lab2` before `lab3` is added.

## Lab setup

- **Instance:** Amazon Linux 2023, `t3.micro`, Mumbai region (`ap-south-1`)
- **Example instance name:** `sanjay-linux-lab`
- **Example key pair:** `sanjay-ssh-key.pem` (RSA, `.pem` format)
- **Login user:** `ec2-user` · **Port:** 22 (SSH)
- **Security group:** allow SSH only from your own IP — never `0.0.0.0/0`

## Steps

1. In the AWS Console, open **EC2 → Launch instance**.
2. Name it, choose **Amazon Linux 2023** and **t3.micro**.
3. Create a new RSA key pair in `.pem` format and download it once.
   Store it safely — AWS cannot give you another copy.
4. Restrict the security group SSH rule (port 22) to **My IP**.
5. Launch, wait for **Running** and status checks to pass.
6. Open **Connect → SSH client** and copy the `ssh` command shown there.
7. Connect with each client (commands in
   [`commands/ssh-commands.md`](commands/ssh-commands.md)) and create the
   marker folders `lab1`, `lab2`, `lab3`.
8. Terminate the instance when finished so hourly billing stops.

## Key ideas

- **Key-pair login:** AWS keeps the public key; your client proves it holds
  the matching private key. No password is sent.
- **`.pem` vs `.ppk`:** CMD, Git Bash and MobaXterm use the AWS `.pem`
  directly. Only PuTTY needs conversion to `.ppk` with PuTTYgen.
- **Host key fingerprint:** on first connection, verify the fingerprint
  before typing `yes`. It is stored in `known_hosts` afterwards.
- **SFTP:** MobaXterm browses server files over the same SSH connection.

## Security habits

- Never share, commit, email or screenshot the private key.
- Allow port 22 only from your IP, VPN or bastion.
- Delete lab keys and terminate lab instances the same day.
- In production, prefer SSM Session Manager or a bastion with audit logs
  over direct public SSH.

## About the author

**Sanjay Nath** — BTech Artificial Intelligence & Data Science (2027),
Meenakshi College of Engineering, Chennai. Learning AWS Cloud through
hands-on labs documented in public.

- LinkedIn: https://www.linkedin.com/in/sanjay-nath-188407383/
- GitHub: https://github.com/Sanjaynath4229
