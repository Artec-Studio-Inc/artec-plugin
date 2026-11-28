# Artec

Artec is where short-form creators make their videos and find brand deals. This plugin connects your AI assistant
(Claude, Claude Code, ChatGPT or Codex) to your Artec account, so you can ask it to:

- **find brand deals** you can apply to, in your own words ("TikTok skincare deals paying $100+ per video, faceless"),
  and read a deal's full brief and how to apply;
- **see example videos** from brands that are working, by format, niche and platform;
- **analyze a video** with the Artec Analyzer and get fixes for its hook, retention and call to action;
- **write a script** from a deal's brief, saved to your Idea Bank and ready to film in the Artec app;
- **work on your video drafts**: read what's said in them and how they're cut, run Artec's Quick edit in one of your
  presets (using credits), change texts, captions, overlays, sounds and the cut, and make the finished video. Every change is a saved version you can undo, and it shows in the
  Artec web editor when you have the draft open;
- **organize your work**: see your projects, make and update them, keep files, scripts and finished videos in them, save
  videos as inspiration, and add, change or complete your own tasks. A task to post is a reminder: Artec doesn't post for you;
- **know you**: see your profile, niches and how you like to be paid, the social accounts you connected, and how they and
  your videos are doing, so its advice fits you.

All of it works with an Artec Creator or Pro plan, or a trial of one.

It also teaches the assistant how Artec drafts work (`skills/artec-editing`), how brand deals pay and what to look
for (`skills/artec-deals`), and how to read your numbers and decide what to make next (`skills/artec-performance`).

## What it connects to

One server: Artec's MCP server at `https://api.artec.app/mcp`, run by Artec. When you first use it, you sign in with
your Artec account and choose what to allow:

| Permission | What the assistant can do |
| --- | --- |
| Read your drafts and brand deals | Search deals and example videos, and read your video drafts and what's said in them. It can't change anything. |
| Analyze videos, write scripts and run Quick edits, using credits | Run the Artec Analyzer on videos you share, write scripts into your Idea Bank, and, with editing allowed, run Artec's Quick edit on your drafts. Each uses your Artec credits, the same as in the app (usually 1; a Quick edit 1 for every 5 minutes of footage). |
| Edit your drafts | Change your drafts and make a draft's video, kept in your Artec storage. Every change can be undone. |
| Organize your projects, inspiration and tasks | See and update your projects, saved videos and tasks, and add to them. Files count against your Artec storage. It can't delete any of them. |
| See your profile, connected accounts and analytics | See your profile, the social accounts you connected, and their followers, views, engagement and posts. It can't change any of this. |

The assistant only ever sees your own Artec account. Artec never gives it your password, your social account logins or your
bank or payment details, and it
can't apply to deals, message brands, post, delete drafts or move money for you. A video you ask Artec to analyze is
stored in your Artec account like any upload.

You can disconnect at any time in your assistant's settings, which removes its access. How Artec handles your data:
[privacy policy](https://artec.app/privacy-policy). Using Artec: [terms](https://artec.app/terms).

## Install

- **Claude:** add Artec from the connectors or plugins directory, or in Claude Code run
  `/plugin marketplace add Artec-Studio-Inc/artec-plugin`, then `/plugin install artec@artec`, and sign in from `/mcp`.
- **ChatGPT and Codex:** install Artec from the plugin directory and sign in.

## Help

Setup and questions: [help.artec.app](https://help.artec.app/en/articles/17743435-use-artec-in-chatgpt-claude-and-muse)
or support@artec.app. Every tool, with what it reads or changes, its scopes and its limits: [TOOLS.md](TOOLS.md).

## License

The plugin's files (this README, the manifests and the skill) are under the [MIT License](LICENSE). The Artec service
they connect to is covered by Artec's terms.
