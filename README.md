*This project has been created as part of the 42 post-curriculum by nbarbosa and gtourdia.*

# Snow Crash

![Preview](https://github.com/sousampere/42_snow-crash/blob/main/preview.png?raw=true)

> A cybersecurity project from the 42 curriculum: a deliberately vulnerable
> virtual machine to be broken, one account at a time.

Snow Crash is an introduction to offensive and defensive security. You are
dropped onto a hardened-but-flawed Linux VM as the lowest-privilege user and
have to climb it: each level hides a **flag** that only the *next* account is
allowed to read, and that flag is the SSH password for the following level. To
move up, you have to understand the program or service in front of you well
enough to turn its own behaviour against it.

The point isn't the flags. It's learning to read unfamiliar code, reason about
how it handles input and privileges, and spot the gap between what a system was
*meant* to do and what it can actually be *made* to do — so you stop writing
those weaknesses into your own software.

---

## How it works

- Each level runs as a user `levelNN`. The matching flag lives in
  `/home/flagNN/.flag`, readable only by `flagNN`.
- You can't read it directly. You have to exploit the binary, service, or
  misconfiguration available to `levelNN` to execute code (or leak data) **as
  `flagNN`**.
- The flag you recover is the SSH password for `levelNN+1`. Repeat, 11 times.
- No hints on the machine, no brute force, no modifying the VM — only the
  running system and the tools already on it.

```
level00@snowcrash:~$ <exploit>
<flag string>
level00@snowcrash:~$ exit
$ ssh level01@<vm-ip> -p 4242
Password: <flag string>
level01@snowcrash:~$ _
```

---

## What the levels cover

The chain deliberately walks across many languages and technologies — no two
levels break the same way. Every exploit below was solved and must be
explainable, step by step, at peer-evaluation.

| Level   | Technique                                                      | Lesson |
|---------|---------------------------------------------------------------|--------|
| level00 | Flag hardcoded in a group-readable binary (`strings`)         | Secrets compiled into a readable binary are not secret |
| level01 | Secret leaked in a process's command-line arguments           | `ps` / `/proc/<pid>/cmdline` expose args to everyone |
| level02 | Secret written to a world-readable temp file                  | File mode, not ownership, is what gates access |
| level03 | CMake `include()` injection via a writable workspace          | `include()` *executes* — a writable path is code execution |
| level04 | m4 template injection (`syscmd`) via a writable template      | Macro processors run shell commands during expansion |
| level05 | Overwrote a WASM module run by `wasmtime --dir=/`              | Writable executable + sandbox opened to `/` = arbitrary access |
| level06 | Perl regex code execution (`use re 'eval'` + writable config) | `(?{ ... })` blocks run code when the pattern is attacker-controlled |
| level07 | Python jail escape via object introspection                   | Name-filtering (`import`, `open`) is not a sandbox |
| level08 | Broken auth check (`state >= AUTH`) on a socket daemon        | An off-by-one comparison skips the whole password step |
| level09 | Hardcoded token recovered with `strings` (+ a byte oracle)    | Embedded tokens leak; debug messages leak even more |
| level10 | Command injection through a WASM → QuickJS pipeline (**boss**) | Two chained bugs: attacker-controlled input + `popen()` injection |

The **boss fight** (level10) chains two technologies: a group-writable WASM
module feeds a forged, signature-valid token into a JavaScript validator that
concatenates it into a shell command. Reconstructing the binary protocol,
forging a token that both passes the FNV-1a signature check *and* injects a
command, is the hardest part of the mandatory path.

---

## Recurring themes

Reading the chain end to end, the same handful of mistakes keep recurring — the
real takeaway of the project:

- **Confused privilege** — a privileged process (SUID binary, systemd timer,
  daemon) acts on input or files an unprivileged user controls.
- **Secrets in the wrong place** — in a readable binary, in process arguments,
  in a world-readable file. Ownership is irrelevant if the permission bits or
  the location already give it away.
- **Interpreters that do more than you think** — CMake `include()`, m4
  `syscmd`, Perl regex eval, WASI `--dir=/`, Python introspection, `popen()`.
  "Templating" or "validation" code quietly reaches a shell.
- **Checks that don't check** — a `>=` where `==` was meant; filtering names
  instead of capabilities.

---

## Repository layout

```
levelNN/
├── flag          # the recovered flag
└── resources/    # notes, scripts, and the security lesson for that level
```

Each `resources/notes.md` documents the *reasoning*, not just the result: how
the target was found, why the vulnerability exists, the exact exploit, and the
questions a defense evaluation is likely to ask. Scripts and payloads used
(e.g. the WASM modules, the m4/CMake injections, the socket exploit) live
alongside their notes.

No binaries are committed — as required by the subject, any file needed from
the VM is pulled down live during evaluation.

---

## Status

Mandatory part complete: **level00 → level10**, including the boss fight.
Every exploit is reproducible and explainable. Five bonus levels — each using a
technique that appears nowhere in the main chain, and considerably harder —
remain as further work.

---

*42 security project · solved as a group · built on a provided `.ova` appliance
run in VirtualBox.*

# 🚀 Made by

[gtourdia / @sousampere](https://github.com/sousampere)


![Logo](https://github.com/sousampere/sousampere/blob/main/42mulhouse.png?raw=true)
