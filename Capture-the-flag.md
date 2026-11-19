# Capture the flag

## What a CTF is

A CTF (Capture The Flag) is a security competition: the organizers set up machines with known weaknesses, and players have to break into them to find a secret text called the *flag*.

## How a player breaks into a machine

Breaking into a machine usually follows three steps.

### 1. Reconnaissance

The player scans the machine to learn what software it runs.
The most common tool is `nmap` with version detection (`nmap -sV`), which prints something like this:

```text
PORT    STATE SERVICE VERSION
22/tcp  open  ssh     OpenSSH 7.4p1 Debian 10+deb9u7 (protocol 2.0)
80/tcp  open  http    Apache httpd 2.4.49 ((Unix))
```

From this output the player knows, or guesses, a few facts: the operating system (Debian), the products (OpenSSH, Apache httpd) and their versions (7.4p1, 2.4.49).
Sometimes there is less information: only the operating system, or a product without a version.
Version detection can also be wrong, or the server can hide its version on purpose.

### 2. Looking for known vulnerabilities

With those clues, the player looks for vulnerabilities that are already public for that software and version, identified by their [CVE](Domain-concepts#cve).
Done by hand, this means searching the web, reading long lists of CVEs, and checking one by one whether the version on the machine is affected.
It often takes hours.

### 3. Exploitation

Once the player has a promising vulnerability, they look for a public [exploit](Domain-concepts#exploit) and use it to get into the machine.
Not every vulnerability is useful in a CTF: the most valuable ones can be exploited over the network, without credentials, and let the player run commands on the machine.

Next: [Domain concepts](Domain-concepts).
