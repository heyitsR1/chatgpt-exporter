# ChatZippy: ChatGPT Exporter for Chrome

**Export ChatGPT chats, projects and files to PDF, Markdown, JSON or ZIP, download a whole ChatGPT project in one click, move a project to Codex, and back up your entire ChatGPT account to your computer.**

ChatZippy is a free Chrome extension. It runs in your browser, uses the ChatGPT login you already have, and your chats never reach our servers.

[**Add ChatZippy to Chrome (free)**](https://chromewebstore.google.com/detail/chatzippy-chatgpt-exporte/oklibpdnbjamgojhpplgpjcfcaolgoej?utm_source=github) · [Website](https://tailsgate.com/chatgpt-exporter?utm_source=github) · [How to use](https://tailsgate.com/chatgpt-exporter/how-to-use?utm_source=github) · [Guides](https://tailsgate.com/chatgpt-exporter/blog?utm_source=github)

![ChatZippy: save any ChatGPT chat with its files](images/01-chat.png)

## What it does

| You want to… | ChatZippy |
|---|---|
| Save one ChatGPT chat as a file | **Download** button next to Share on chatgpt.com: PDF, Markdown, JSON, or a ZIP with every upload and generated image |
| Download a whole ChatGPT project | **Download Entire Project**: one ZIP with the project instructions, a `files/` folder and a `chats/` folder |
| Download all files from a ChatGPT project | **Download All Files**, from the side panel while the project is open |
| Back up your entire ChatGPT account | **Export everything**: your chats, projects, files, images and memory, saved to a folder. Run it again and only new chats are added |
| Continue a chat that hit the length limit | **Continue** opens a new chat (in the same project) with the whole conversation attached and a recap prompt ready |
| Move a ChatGPT project to Codex | One click builds a Codex-ready folder: `AGENTS.md` with the project instructions, files in `docs/`, every chat in `chats/` |
| Find something you said months ago | The **Library** searches every message, not just chat titles. The index stays on your computer |

Free: 5 chat exports a day, one full project export, and a sample of Export everything. [Pro](https://tailsgate.com/chatgpt-exporter/pro?utm_source=github) removes the limits.

## How do I export a ChatGPT chat to PDF or Markdown?

1. [Install ChatZippy](https://chromewebstore.google.com/detail/chatzippy-chatgpt-exporte/oklibpdnbjamgojhpplgpjcfcaolgoej?utm_source=github) and open the chat on chatgpt.com.
2. Click **Download** next to Share (or click the ChatZippy icon).
3. Pick **PDF**, **Markdown**, **JSON** or **ZIP with attachments**. PDF opens Chrome's print window: choose **Save as PDF**. The other formats go straight to your Downloads folder.

The whole conversation is exported, not just the messages currently loaded on the page. Code blocks, tables and web sources come through intact. Full guide: [Export a ChatGPT conversation to PDF](https://tailsgate.com/chatgpt-exporter/blog/export-chatgpt-conversation-to-pdf?utm_source=github).

## How do I download all files from a ChatGPT project?

![Download a whole ChatGPT project as one ZIP](images/02-project.png)

1. Open the project on chatgpt.com and click the ChatZippy icon. The side panel lists the project's files and chats.
2. Click **Download Entire Project** for everything in one ZIP, or **Download All Files** / **Download All Chats** for just one half.
3. **Export settings** picks the chat formats (Markdown, PDF, JSON).

ChatGPT itself has no "download all" for a project's files. Full guide: [Export a ChatGPT project](https://tailsgate.com/chatgpt-exporter/blog/export-chatgpt-project?utm_source=github).

## How do I back up my entire ChatGPT account?

![Back up your whole ChatGPT account to a folder](images/03-everything.png)

1. Click the ChatZippy icon, then **Export everything**. A page opens and finds what's in your account.
2. Pick a folder on your computer.
3. It saves your chats, projects, files, images, memory and profile into that folder. If it stops, open it again: only what's missing is added.

The folder also gets `CONTEXT.md` and `AGENTS.md` context packs, so you can hand your history to another AI assistant.

**ChatZippy vs ChatGPT's built-in "Export data":** the built-in export (Settings → Data controls → Export data) emails a link to one ZIP with an `index.html` viewer and JSON. The link expires after 24 hours, and it doesn't give you each chat as its own PDF or Markdown file, or each project as its own folder. ChatZippy saves real, readable files, organised by project, whenever you want, and can update the backup later. Use both if you like.

## My ChatGPT chat is too long. How do I continue it in a new chat?

When ChatGPT says *"You've reached the maximum length for this conversation"*, click **Continue** (next to Download). A new chat opens in the same project with the whole conversation attached and a prompt ready. ChatGPT recaps the goal, the decisions and what's still open, and you carry on. Guide: [ChatGPT context window full](https://tailsgate.com/chatgpt-exporter/blog/chatgpt-context-window-full?utm_source=github).

## How do I move a ChatGPT project to Codex?

Open the project, click the ChatZippy icon and choose **Move to Codex**. You get a folder with `AGENTS.md` (the project's instructions), the project files in `docs/` and every chat in `chats/`, plus a prompt to paste into Codex (desktop app, terminal or editor) that unpacks it.

Codex has no import for ChatGPT projects (OpenAI's import covers Claude Code, Claude Cowork and Cursor), so a folder is the way across. Full guide, including the free by-hand route: [How to move a ChatGPT project to Codex](https://tailsgate.com/chatgpt-exporter/blog/move-chatgpt-project-to-codex?utm_source=github).

## Screenshots

| | |
|---|---|
| ![Export a ChatGPT chat](images/01-chat.png) | ![Download a ChatGPT project](images/02-project.png) |
| ![Back up your ChatGPT account](images/03-everything.png) | ![Your export, done](images/04-done.png) |
| ![Search every ChatGPT message](images/05-library.png) | |

## FAQ

**Is ChatZippy free?** Yes. The free version exports 5 chats a day, one full project, and a sample of Export everything, with no account and no trial that ends. Pro (monthly, yearly or a one-time lifetime licence) removes every limit.

**Are my chats uploaded anywhere?** No. Exports, backups and the search index are built and stored on your computer. What does reach our server: a licence check for Pro, counts of the buttons and steps you use (a random id, no titles, names or content), and a problem report when you send one. The [privacy policy](https://tailsgate.com/chatgpt-exporter/privacy?utm_source=github) lists every request.

**Do I need to log in to anything?** No. It uses the chatgpt.com session you already have.

**Which browsers?** Chrome, and Chromium browsers that install from the Chrome Web Store, such as Brave. In Brave, Export everything needs `brave://flags/#file-system-access-api` enabled.

**Do I need a paid ChatGPT plan?** No. It works with the chats, projects and files your own signed-in account can open on chatgpt.com, on the free plan too.

**Is this the same as the other extensions called ChatGPT Exporter?** No. Several tools use that name. ChatZippy is the Chrome Web Store listing "ChatGPT Exporter: Save Chats, Projects & Files to PDF, Markdown, ZIP", whose support link goes to tailsgate.com/chatgpt-exporter. I ran five exporter extensions on one test chat on 21 December 2026 and wrote up what each saved, including where the others are better: [ChatGPT Exporter alternatives](https://tailsgate.com/chatgpt-exporter/blog/chatgpt-exporter-alternatives?utm_source=github).

**Something isn't working?** See [troubleshooting](https://tailsgate.com/chatgpt-exporter/troubleshoot-guide?utm_source=github) or [write to support](https://tailsgate.com/chatgpt-exporter/support?utm_source=github). A real person answers, usually within 12 hours.

## About this repository

This is ChatZippy's public home on GitHub: features, how-tos and screenshots. The extension itself installs from the [Chrome Web Store](https://chromewebstore.google.com/detail/chatzippy-chatgpt-exporte/oklibpdnbjamgojhpplgpjcfcaolgoej?utm_source=github). Questions and feature requests are welcome in [Issues](../../issues).

---

ChatZippy is an independent tool. It is not affiliated with, endorsed by or sponsored by OpenAI. ChatGPT and Codex are trademarks of OpenAI. ChatZippy only exports the chats, projects and files your own ChatGPT account can already open.
