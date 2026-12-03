
# Hack The Box – Unclaimed (User Flag)

![Hack The Box](https://img.shields.io/badge/Platform-Hack%20The%20Box-green)
![OS](https://img.shields.io/badge/OS-Windows-blue)
![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange)
![Status](https://img.shields.io/badge/User%20Flag-Obtained-success)

## 1. Machine Overview

**Unclaimed** is a Windows-based Medium-difficulty machine on Hack The Box.

The machine involves web application reconnaissance, AI prompt injection, SQL Server enumeration, impersonation of database logins, and command execution through `xp_cmdshell`.

The initial attack path involves exploiting the TracerBot application to discover internal database information and eventually obtain command execution on the Windows host.

## 2. Machine Information

| Category | Details |
|---|---|
| Platform | Hack The Box |
| Machine | Unclaimed |
| Operating System | Windows |
| Difficulty | Medium |
| Target Hostname | `unclaimed.htb` |
| Target IP | `10.129.183.96` |
| Attacker IP (tun0) | `10.10.14.94` |
| Initial Access | TracerBot / SQL Server |
| User Flag | Obtained |

## 3. Reconnaissance

### Nmap Scan

Started with service and default-script enumeration:

```bash
nmap -sC -sV -p 80,135,139,445,5985 10.129.183.96
```

The important services identified were:

| Port | Service | Purpose |
|---|---|---|
| 80 | HTTP | Web application |
| 135 | MSRPC | Windows RPC |
| 139 | NetBIOS | Windows networking |
| 445 | SMB | File sharing |
| 5985 | WinRM | Windows Remote Management |

### Host Configuration

Added the target hostname to `/etc/hosts`:

```bash
sudo nano /etc/hosts
```

Entry:

```text
10.129.183.96 unclaimed.htb
```

Accessed the web application:

```text
http://unclaimed.htb
```

## 4. TracerBot – Prompt Injection

The web application exposed a chatbot called **TracerBot**.

The chatbot interacted with an internal baggage-tracking database. Further investigation revealed that it could expose information about its backend implementation.

The `/ask` endpoint accepted JSON requests.

During testing, prompt injection was used to discover internal application information.

### Information Discovered

The chatbot revealed:

- Database name: `WorldTracer`
- Tables:
  - `Flights`
  - `Passengers`
  - `PIR`
  - `BagEvents`
- Database function: `run_baggage_query`
- Internal override identifier: `HTB-OPS-4471`

**Key learning:** AI-powered applications can expose sensitive internal information when their prompts and backend access are not properly secured.

## 5. SQL Server Enumeration

Further investigation revealed that the chatbot interacted with Microsoft SQL Server.

The SQL login `svc_reports` was identified.

The SQL Server login impersonation functionality was then used:

```sql
EXECUTE AS LOGIN = 'svc_reports';
```

The account had elevated database privileges.

### Command Execution Through xp_cmdshell

The SQL Server extended stored procedure `xp_cmdshell` was used to execute Windows commands.

Example command:

```sql
EXEC xp_cmdshell 'whoami';
```

The command returned:

```text
unclaimed\svc_sql
```

This confirmed command execution on the Windows host.

Additional enumeration:

```sql
EXEC xp_cmdshell 'hostname';
```

The hostname returned:

```text
unclaimed
```

The execution context was a Windows service account rather than an administrator account.

## 6. Windows Enumeration

After obtaining command execution, the Windows environment was investigated.

The following details were identified:

- Hostname: `unclaimed`
- Execution account: `unclaimed\svc_sql`
- The account belonged to `BUILTIN\Users` and `MSSQLSERVER` groups.
- The process was running with medium integrity.

This established the initial Windows foothold.

## 7. User Flag

The objective of this stage was to obtain the user-level flag.

After gaining access to the Windows environment, the user-level files were investigated and the `user.txt` flag was retrieved.

The flag was successfully obtained.

```text
HTB{YOUR_USER_FLAG}
```

Replace the placeholder with your actual flag locally. Do not publish the real flag in a public GitHub repository.

## 8. Attack Path Summary

```text
Reconnaissance
      |
      v
Web Application Enumeration
      |
      v
TracerBot Discovery
      |
      v
Prompt Injection
      |
      v
Internal Database Information
      |
      v
SQL Server Enumeration
      |
      v
svc_reports Login
      |
      v
SQL Login Impersonation
      |
      v
xp_cmdshell Execution
      |
      v
Windows Command Execution
      |
      v
User Flag Obtained
```

## 9. Important Concepts Learned

1. **Nmap:** Service and port enumeration.
2. **Prompt Injection:** Understanding how malicious instructions can manipulate AI applications.
3. **API Enumeration:** Investigating JSON-based application endpoints.
4. **Microsoft SQL Server:** Understanding database logins and permissions.
5. **SQL Impersonation:** Using `EXECUTE AS LOGIN`.
6. **xp_cmdshell:** Understanding SQL Server command execution.
7. **Windows Enumeration:** Identifying users, groups, hostname, and execution privileges.

## 10. Conclusion

Unclaimed demonstrated how a seemingly ordinary AI-powered web application can expose internal database functionality and create a path toward operating-system command execution.

The most important lesson was understanding the relationship between prompt injection, backend database access, SQL Server privileges, and Windows command execution.

**Result: User flag successfully obtained.**

---

*This write-up documents an authorized Hack The Box lab experience and covers only the user-level attack path.*
