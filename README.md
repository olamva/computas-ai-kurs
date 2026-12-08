# Trondheim Profane Farm

A browser game that teaches English swear words on a 3D farm. A Three.js menu leads to a Babylon.js farm scene. The game has explicit language and an age check.

## Run

```sh
npm install
npm run dev
```

`npm run build` writes a static site to `dist/`. The app uses client-side routes, so configure the host to serve `index.html` for each unknown path.

## Workshop

The game comes from a Computas workshop about coding with AI agents. `workshop-trondheim-guide.md` is the guide, in Norwegian. `previous_workshop/` holds the material from an earlier workshop.

To use the terminal aliases from that workshop, copy `previous_workshop/` to `~/.config/coding-with-ai-workshop/`, then run:

```sh
source $HOME/.config/coding-with-ai-workshop/source-in-shell/add_agents_claude_md.sh
source $HOME/.config/coding-with-ai-workshop/source-in-shell/git_worktree_helper.sh
```
