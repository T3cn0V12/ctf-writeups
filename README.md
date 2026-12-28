# CTF Writeups

A repository for documenting lessons from authorized Capture The Flag challenges and security training labs.

Writeups will focus on the challenge context, learning process, and defensive takeaways where relevant.

## Platforms

- [OverTheWire](OverTheWire/README.md): Bandit, Natas, and Leviathan, with a writeup template for every level.
- [TryHackMe](TryHackMe/README.md): room writeups and a reusable room template.
- [Hack The Box](HackTheBox/README.md): machine writeups and a reusable machine template.

Each OverTheWire level has its own Markdown file. Put supporting files in that challenge's `files/` directory and link to them from the writeup.

## Organizing GitHub repositories

GitHub repositories cannot contain other repositories as sub-repositories. The `blue`, `red`, and `programming` repositories are separate repositories, not folders that can hold your existing repositories.

To group repositories under one owner, create a GitHub organization and transfer each repository to it. On a repository, open **Settings → General → Danger Zone → Transfer ownership**, then enter the organization name and confirm. You need permission to create or use the organization and to transfer each repository. Alternatively, keep the repositories under your account and organize them with topics such as `blue-team`, `red-team`, and `programming`.
