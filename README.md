# prompt-sync

Private Markdown notes, prompts, and handoffs shared between personal and work machines.

## Folders

- `prompts/` — reusable prompts and templates.
- `notes/` — notes, context, and handoffs between machines.

## Set up each machine

Sign in to GitHub as **Kyrtaax**, then clone this repository using Git or GitHub Desktop:

```sh
git clone https://github.com/Kyrtaax/prompt-sync.git
cd prompt-sync
```

Use the same GitHub account on both machines. If your work machine uses another account, invite that account through **Settings → Collaborators**.

## Daily workflow

Before editing:

```sh
git pull --ff-only
```

After editing and saving your Markdown files:

```sh
git status
git add prompts/ notes/ README.md
git commit -m "Update notes and prompts"
git push
```

On the other machine, run `git pull --ff-only` to receive the updates. Sync requires a commit, push, and pull; it is not automatic. Pull before starting work and push before switching machines to reduce conflicts.

You can also add or edit `.md` files directly on GitHub using **Add file** or the pencil icon, then commit your changes.

Keep passwords, API keys, and confidential employer or client information out of this repository. Use it on your work machine only as permitted by your employer.
