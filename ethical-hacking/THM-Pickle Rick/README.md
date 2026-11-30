# TryHackMe – Pickle Rick

## 1. Project Overview

This project documents my completion of the **Pickle Rick** room on [TryHackMe](https://tryhackme.com/). The challenge involved compromising a vulnerable web application, obtaining access to the underlying Linux system, locating hidden flags, and escalating privileges to root.

Throughout this exercise, I practised network reconnaissance, web directory enumeration, source-code inspection, credential discovery, command injection, reverse shell establishment, Linux filesystem navigation, and privilege escalation.

The objective was to retrieve all three flags and complete the room.

## 2. Lab Environment and Tools

### Environment

- **Platform:** TryHackMe
- **Room:** Pickle Rick
- **Target:** Linux machine
- **Attacker Machine:** Kali Linux
- **Network Connection:** TryHackMe VPN (tun0)

### Tools Used

| Tool           | Purpose                                         |
| -------------- | ----------------------------------------------- |
| Nmap           | Network scanning and service enumeration        |
| Gobuster       | Web directory and file enumeration              |
| Browser        | Web application inspection and interaction      |
| Netcat         | Establishing and receiving a reverse shell      |
| Python 3       | Reverse shell execution                         |
| revshells.com  | Generating a Python reverse shell payload       |
| Linux commands | Filesystem enumeration and privilege escalation |

## 3. Methodology and Practical Walkthrough

### 3.1 Room Preparation and Target Identification

I started the Pickle Rick room on TryHackMe and deployed the target machine. Once the machine was running, TryHackMe provided its IP address, which I used as the target for subsequent reconnaissance.

The assigned target IP address was recorded before proceeding with the assessment.

**Screenshot:**

- `questions.png` – TryHackMe room questions and objectives.
- `ip_address.png` – Target IP address provided after starting the machine.

### 3.2 Network Reconnaissance Using Nmap

I began the assessment by performing a network scan against the target machine using Nmap.

Command:

```bash
nmap -v -A <TARGET_IP>
```

The options used:

- `-v`: Enables verbose output, it provides additional information about the scan.
- `-A`: Enables aggressive scan functionality, mostly used for CTFs and not real environments due to the noise it makes.

The scan identified two open ports:

| Port | Service | Protocol |
| ---- | ------- | -------- |
| 22   | SSH     | TCP      |
| 80   | HTTP    | TCP      |

Port 22 indicated that an SSH service was available, while port 80 indicated that a web server was running.

Since the web server was accessible, I proceeded to investigate the website through a browser.

**Screenshot:**

- `open_ports.png` – Nmap scan showing the discovered open ports.

### 3.3 Web Application Enumeration

I accessed the target web server through my browser using its IP address. There are 3 things I normally do when I find a webserver, I crawl the website, I inspect page source and lastly I perform directory enumeration.

I inspected the homepage and viewed its HTML source code. During this inspection, I discovered a username embedded in a comment within the page source.

This was an important finding because information exposed in HTML comments can sometimes reveal details that are not visible on the rendered webpage.

**Screenshot:**

- `view_page_source.png` – Homepage source code showing the discovered username.

#### Directory and File Enumeration Using Gobuster

To identify additional resources and potentially hidden directories, I used Gobuster.

Command:

```bash
gobuster dir -u http://<TARGET_IP> -x php,html,css,js,txt,pdf -w /usr/share/wordlists/dirb/common.txt
```

Explanation:

- `dir`: Specifies directory and file enumeration mode.
- `-u`: Specifies the target URL.
- `-x`: Specifies file extensions to search for.
- `-w`: Specifies the wordlist used during enumeration.

The scan identified several accessible resources, including `/assets`, `/robots.txt`, and `portal.php`.

These discoveries provided additional opportunities for investigating the web application.

**Screenshots:**

- `directory_enum.png` – Gobuster enumeration command.
- `gobuster_results.png` – Results returned by Gobuster.
- `assets.png` – Accessible assets directory discovered during enumeration.

#### Inspecting robots.txt

I proceeded to inspect the `robots.txt` file discovered during directory enumeration.

The file contained an unusual string of characters. At the time, it was not immediately obvious what the string represented. Further investigation revealed that it was a password.

Combined with the username discovered earlier in the homepage source code, this provided the credentials needed to access the application's login functionality.

**Screenshot:**

- `robots.png` – robots.txt containing the unusual string.

### 3.4 Initial Access and Command Injection

During enumeration, I discovered `portal.php`, which presented a login interface.

Using the previously discovered username and password, I successfully accessed the portal.

After logging in, I encountered an input field that allowed commands to be executed on the underlying system.

I tested the functionality by entering:

```bash
ls -la
```

The application returned a listing of files and directories, confirming that the input field was executing operating system commands.

This indicated a command injection vulnerability that could be exploited to interact with the underlying Linux environment.

**Screenshots:**

- `portal.png` – Login portal discovered during enumeration.
- `contents.png` – Output of the `ls -la` command through the input field.

#### Handling Restricted Commands

I attempted to use the `cat` command to read a file containing one of the flags. However, the application indicated that the command was disabled.

Rather than continuing with an approach that was restricted by the application, I decided to establish a reverse shell. This would provide a more interactive command-line session and make further enumeration easier.

**Screenshot:**

- `disabled_command.png` – Attempt to execute the restricted `cat` command.

### 3.5 Establishing a Reverse Shell

Before generating the reverse shell payload, I needed to determine whether Python 3 was installed on the target machine.

I executed:

```bash
which python3
```

The command returned the location of the Python 3 executable, confirming that Python 3 was available.

**Screenshot:**

- `python3_check.png` – Checking for Python 3 on the target system.

#### Preparing the Netcat Listener

Next, I prepared my Kali Linux machine to receive an incoming connection.

I started a Netcat listener using the port selected for the reverse shell.

The listener was configured to wait for an incoming connection from the target machine.

**Screenshot:**

- `listener.png` – Netcat listener running on the attacker machine.

#### Generating the Reverse Shell Payload

I used [revshells.com](https://www.revshells.com/) to generate a Python reverse shell payload.

I supplied my TryHackMe VPN interface address (`tun0`) and the listening port configured in Netcat.

Using the VPN interface address was important because it allowed the target machine to communicate back to my Kali machine through the TryHackMe network.

**Screenshots:**

- `revshell.png` – Generating the Python reverse shell payload using revshells.com.
- `revshell_command.png` – Executing the generated payload through the vulnerable web application's input field.

#### Successful Reverse Shell Connection

After executing the generated payload, I returned to my Netcat listener.

The listener successfully received an incoming connection from the target machine, confirming that the reverse shell had been established.

I now had an interactive shell that allowed me to perform further enumeration and navigate the target's filesystem.

**Screenshot:**

- `revshell_successful.png` – Netcat showing the established reverse shell connection.

### 3.6 Flag Discovery and Filesystem Enumeration

With shell access established, I continued exploring the target machine's filesystem to locate the remaining flags.

The challenge required retrieving three flags.

The first flag was found during my earlier filesystem investigation. I believe it was located somewhere under:

```text
/var/www/html
```

I did not capture a separate screenshot of this discovery, but the first flag was included in my completed room answers.

I subsequently navigated to the home directory and explored Rick's directory.

```bash
cd /home
ls -la
```

I located Rick's directory and continued exploring its contents until I discovered the second flag.

**Screenshot:**

- `second_flag.png` – Second flag discovered within Rick's directory.

### 3.7 Privilege Escalation

After retrieving the second flag, I proceeded to investigate the privileges available to my current user.

I used:

```bash
sudo -l
```

This command lists the commands that the current user is permitted to execute through sudo.

The output revealed that the user had unrestricted sudo privileges without requiring a password.

The relevant permission was:

```text
(ALL : ALL) NOPASSWD: ALL
```

This meant that the current user could execute commands with elevated privileges, including obtaining a root shell.

I exploited this misconfiguration by executing:

```bash
sudo -i
```

This successfully opened a root shell.

I then navigated to the root user's home directory and retrieved the final flag.

```bash
cd /root
ls -la
```

**Screenshot:**

- `root_flag.png` – Privilege enumeration using sudo and successful escalation to root, followed by retrieval of the final flag.

### 3.8 Lab Completion

After successfully retrieving all three flags, I returned to TryHackMe and submitted my answers.

All three flags were accepted, and the room displayed 100% completion.

I subsequently terminated the target machine.

**Screenshots:**

- `terminate_machine.png` – Terminating the target machine after completing the exercise.
- `room_completed.png` – TryHackMe confirming successful completion with all three flags correct.

## 4. Challenges Encountered

During this exercise, I encountered a few situations that required me to adjust my approach.

**Restricted command execution**

The web application's input field did not permit the use of the `cat` command. Instead of relying on the same approach, I investigated the available environment and established a Python reverse shell to obtain a more interactive session.

**Identifying useful information during enumeration**

The username was not directly displayed on the homepage, but was discovered by inspecting the HTML source. Similarly, the password was hidden in the robots.txt file. This reinforced the importance of examining resources beyond what is immediately visible on a website.

**Establishing remote shell access**

Establishing the reverse shell required identifying an available interpreter, configuring a listener, selecting the correct VPN interface address, and executing the generated payload through the vulnerable application.

## 5. Key Lessons Learned

This exercise helped reinforce several practical cybersecurity concepts:

1. **Network reconnaissance:** Identifying open ports and available services provides an initial understanding of a target's attack surface.

2. **Web enumeration:** Hidden directories, files, and HTML comments can expose useful information during an assessment.

3. **Information disclosure:** Sensitive information such as usernames and passwords may be unintentionally exposed through publicly accessible resources.

4. **Command injection:** Improperly handled user input can allow attackers to execute operating system commands on the underlying server.

5. **Reverse shells:** Understanding how reverse shells work is important when investigating command execution vulnerabilities and obtaining interactive access to a compromised system.

6. **Linux filesystem navigation:** Familiarity with Linux directories and commands makes post-exploitation enumeration more effective.

7. **Privilege escalation:** Misconfigured sudo permissions can allow a low-privileged user to obtain root access.

## 6. Conclusion

Completing the Pickle Rick room provided practical experience in identifying and exploiting weaknesses in a vulnerable web application and its underlying Linux environment.

I was able to progress from initial network reconnaissance to web enumeration, credential discovery, command injection, reverse shell establishment, filesystem exploration, and privilege escalation.

One of my main takeaways was the importance of adapting my approach when an initial method does not work. The restriction encountered when attempting to use `cat` encouraged me to investigate alternative ways of interacting with the target system.

Overall, this exercise strengthened my understanding of basic penetration testing methodology, Linux command-line operations, and common web application security weaknesses.



