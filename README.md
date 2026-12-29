# Three.js game starter

A bare starting point for web games: a scene, a camera, a game loop, keyboard and touch input, file loading,
sound, live reload, and one cube that spins and jumps.

Tell your AI agent:

> Make a new game called my-game from https://github.com/srdj-abs/threejs-game-starter

## Make a new game (agents, follow this)

The new game gets its own GitHub repo in the person's own account, with no link back to this one.
Replace `my-game` with their name for it. Make the repo private unless they ask for public.

### 1. Create the repo

**With the GitHub CLI signed in** (`gh auth status` succeeds), on a computer or a remote machine:

```sh
gh repo create my-game --template srdj-abs/threejs-game-starter --private --clone
cd my-game
```

**In a Claude cloud session, or when that command fails**, copy the files with a fresh history:

```sh
git clone --depth 1 https://github.com/srdj-abs/threejs-game-starter my-game
cd my-game
rm -rf .git
git init -b main
git add -A
git commit -m "Start from threejs-game-starter"
```

Then make an empty GitHub repo, the first way that works:

1. `gh api user/repos -f name=my-game -F private=true`
2. Ask the person to create it at https://github.com/new, with no README, licence or .gitignore.

In a cloud session, add the new repo to the session before you push. Then connect it and push:

```sh
git remote add origin https://github.com/THEIR-ACCOUNT/my-game.git
git push -u origin main
```

If no repo can be made yet, carry on without it and push later.

### 2. Make it theirs

```sh
npm pkg set name=my-game
npm install
```

Change the `<title>` in `index.html`. Replace this README with a few lines about the new game.

### 3. Run it and build the game

Read `AGENTS.md`. It says where things are, how to show the game to the person, and when to push.

## See changes live

| Where the agent runs | How you see the game |
| --- | --- |
| Your own computer | `npm run dev`, then open the address it prints. The page reloads on every change. |
| A remote or shared machine | The same, with the settings below. |
| A Claude cloud session | You can't open the session's dev server. The agent publishes the game as a private Claude artifact instead, and your open page updates each time it publishes again. |

On a remote or shared machine, copy `.env.example` to `.env.local` and give each game its own `PORT`. Then open
`http://MACHINE-ADDRESS:PORT`. Anyone who can reach that machine can open the game while it runs. To keep it to
yourself, skip `.env.local` and forward the port from your computer instead:
`ssh -L 5173:localhost:5173 you@machine`, then open `http://localhost:5173`.

## By hand

Needs Node 20.19 or newer in version 20, or 22.12 or newer.

```sh
npm install
npm run dev
```
