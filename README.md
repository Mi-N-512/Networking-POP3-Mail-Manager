# POP3 Mail Manager and Vacation Responder

A console mail manager that connects directly to POP3, authenticates, reads message sizes and headers without downloading bodies, displays a mailbox summary, and lets the user delete selected messages. Messages whose subject contains `prac7` trigger a one-time vacation reply sent over SMTP; replied-to senders are recorded locally to prevent duplicates.

## Requirements

- .NET 8 SDK
- Plain-text POP3 server at `127.0.0.1:110`
- Plain-text SMTP server at `127.0.0.1:25`
- POP3 server support for the `TOP` command

This is a local protocol-learning project. It does not use TLS and should not be pointed at an untrusted or public network.

## Setup and run

Set credentials in the environment; do not put them in source files.

PowerShell:

```powershell
$env:POP3_USERNAME = "your-local-user"
$env:POP3_PASSWORD = "your-password"
$env:MAIL_FROM = "vacation-reply@localhost"
dotnet restore
dotnet run
```

Bash:

```bash
export POP3_USERNAME=your-local-user
export POP3_PASSWORD=your-password
export MAIL_FROM=vacation-reply@localhost
dotnet restore
dotnet run
```

The generated `replied_to.txt` file is intentionally ignored because it can contain email addresses from a real mailbox.

## Project structure

- `POP3ClientApp.cs` — POP3 mailbox workflow, SMTP auto-responder, and reply-state handling.
- `Practical7.csproj` — .NET 8 project configuration.
- `replied_to.txt` — generated private runtime state; not committed.

## Category

Computer Networks — Email, POP3, and SMTP
