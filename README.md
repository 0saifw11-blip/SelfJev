# 🧠 SelfJev - Make Confident Decisions Without the Cloud

[![Download SelfJev](https://img.shields.io/badge/⬇_Download_SelfJev-ff69b4?style=for-the-badge&logo=github&logoColor=white)](https://github.com/0saifw11-blip/SelfJev/releases)

SelfJev is a self-hosted decision model that runs on your own computer. It reads a situation, weighs the options, and gives you a clear, reasoned answer — a label you can act on, with guardrails built in. Nothing is sent to an outside company. Nothing is stored on someone else's server. You download it, you run it, you own it.

Built around the compact selfjev-4b model, SelfJev speaks a simple, predictable interface (the Jev-compatible API) so the answers you get are consistent whether you use it from a desktop tool, a script, or your own little helper app. A Python SDK, a ready-to-run server, fine-tuning support, and RLCD (Reinforcement Learning from Critique and Dialogue) tooling are all included.

---

## ✨ What Is SelfJev?

Think of SelfJev as a tireless assistant whose only job is to make decisions. You describe the case — a support ticket, a form submission, a product description, a batch of survey responses — and SelfJev returns a decision: a category, a yes or no, a risk level, a routing choice. It does this with the model's own reasoning included, so you can see *why* it decided what it decided.

Because it runs locally, it works offline, it keeps your data private, and it costs nothing per question. There are no subscription tiers, no monthly message limits, and no accounts to create.

The name comes from the "Jev" style of decision model — small, sharp, and focused on classification and decisions rather than open-ended chit-chat. That focus is what makes it fast on an ordinary Windows PC.

---

## 🎯 What Can You Do With It?

SelfJev is built for sorting and deciding. Typical uses include:

- **Ticket triage** — route incoming support emails to the right team automatically.
- **Content classification** — tag documents, posts, or product listings into your own categories.
- **Risk flagging** — mark submissions that need a human to look at them.
- **Form and survey coding** — turn free-text answers into clean, countable labels.
- **Quality checks** — score or grade generated text against your own rules.
- **Guardrail decisions** — decide whether a piece of content is allowed, blocked, or needs review.

You define the categories. SelfJev applies them consistently, at speed, across thousands of items.

---

## 🚀 Getting Started: Download and Run on Windows

This section walks you through it from a fresh Windows computer. No programming knowledge is required for the basic setup.

**Step 1 — Visit the download page.**

Go to the official releases page here:

[![Download SelfJev](https://img.shields.io/badge/⬇_Get_SelfJev_Now-blueviolet?style=for-the-badge&logo=github&logoColor=white)](https://github.com/0saifw11-blip/SelfJev/releases)

Visit this link to download the application. The page lists every published version of SelfJev. Choose the newest one at the top of the list.

**Step 2 — Pick the Windows file.**

On the release page you will see a section called *Assets*. Look for the file that mentions Windows. Click it and your browser will begin the download. Depending on your browser, you may need to confirm with a "Keep" or "Save" button — that is normal for files downloaded from the internet.

**Step 3 — Put the download somewhere you can find it.**

Open your **Downloads** folder. If the file you received is a compressed package, right-click it and choose **Extract All**, then confirm. Move the extracted folder somewhere simple, like your Desktop or a folder called `SelfJev` in your Documents. Avoid running it from inside a temporary folder.

**Step 4 — Start the server.**

Open the extracted SelfJev folder. Find the file named `start.bat` (or `SelfJev.exe` if your download included a packaged launcher) and double-click it. A black window will open and start printing text. This is the SelfJev server starting up. **Leave this window open** — closing it stops SelfJev.

**Step 5 — Wait for the ready message.**

The first launch takes a little longer because SelfJev prepares the model files. When the window says the server is ready and shows an address such as `http://localhost:8000`, you are up and running.

**Step 6 — Open it in your browser.**

Type that address into the address bar of Chrome, Edge, or Firefox and press Enter. You will see the SelfJev interface, where you can paste text and receive a decision. If Windows shows a security prompt asking whether to allow the app through the firewall, choose **Allow** so the browser can reach it.

That is the whole install. There is nothing else to configure for basic use.

---

## 🖥️ Making Your First Decision

Once the page is open, you will see a text box and a set of instructions.

1. In the text box, describe the thing you want judged. For example: *"My package arrived three weeks late and the box was crushed."*
2. In the instructions box, tell SelfJev what kinds of answers you want. For example: *"Decide whether this is a complaint, a question, or praise. Answer with one word only."*
3. Press the button to submit.
4. SelfJev replies with the decision — in this case, *complaint* — along with its reasoning.

Try it with five or six real examples from your own work. You will quickly see how well it matches your categories, and you can sharpen the instructions until the answers line up with your judgment.

---

## 🧩 Using SelfJev From Other Tools

If you or someone on your team writes a little Python, SelfJev ships with an SDK that makes it a two-line job to get a decision from your own script. Install the SDK from the SelfJev folder, point it at the local address the server printed, and send your text and instructions. The server answers in the same predictable format every time.

The server itself speaks the Jev-compatible API, which means any tool already built for that style of decision model can be pointed at your SelfJev instance without changes. That is the point of the compatibility: your existing setup keeps working, but now it runs on your machine.

---

## 🛠️ Fine-Tuning and RLCD

Out of the box, selfjev-4b is a general decision model. When you want it to speak your organisation's language, you can fine-tune it on your own examples using LoRA — a lightweight technique that teaches the model your patterns without needing a data centre. A few hundred well-chosen examples are often enough to noticeably sharpen accuracy on your specific task.

RLCD, included in the repository, lets you go further: you provide critique and dialogue around the model's answers and it learns from that feedback, improving its judgment over successive rounds. The repository includes example configurations and notes on preparing your data. The included evaluation tooling lets you compare the tuned model against the original so you can see, in numbers, whether the change helped.

---

## 🔒 Privacy and Guardrails

Everything SelfJev does happens on your computer. Your text, your categories, and your decisions never leave your machine unless you choose to send them somewhere. This makes SelfJev suitable for customer data, internal documents, and anything else you would rather not paste into a public website.

Guardrails are part of the design: you control the allowed answers, you control the instructions, and you can require the model to explain itself. When a decision looks uncertain, you will see that in the reasoning and can route the case to a person.

---

## ❓ Frequently Asked Questions

**Do I need an internet connection?** Only for the initial download. After that, SelfJev runs entirely offline.

**Do I need a powerful computer?** A modern Windows laptop with 16 GB of memory is a comfortable baseline. The 4B model is deliberately compact so it runs on ordinary hardware rather than a workstation.

**Is there a cost per question?** No. There are no accounts, no credits, and no usage limits.

**What happens if I close the black window?** SelfJev stops. Reopen it by double-clicking the start file again.

**Can several people use one installation?** Yes. If you run SelfJev on one machine on your office network, others can reach it at that machine's address.

**Where do my fine-tuning files go?** In the `data` folder inside the SelfJev directory. Back that folder up if you build something valuable.

---

## 🆘 Troubleshooting

**The black window closes immediately.** The folder may be in a protected location. Move the SelfJev folder to your Desktop or Documents and try again.

**The browser says it cannot connect.** Confirm the black window is still open and shows a ready message. If Windows asked about the firewall, make sure you allowed access.

**The first answer takes a long time.** Model files are being prepared. Subsequent answers are much faster.

**The download seems stuck.** Releases pages can be busy. Wait a minute, then refresh the page and start the download again.

---

## 💬 Getting Help

The releases page also hosts version notes describing what changed in each update. If something behaves unexpectedly, check whether a newer release fixes it before doing anything else. Community discussion, example configurations, and tuning recipes live alongside the code in the repository.

---

Keywords: classification, decisions, fine-tuning, guardrails, llm, llm-evaluation, lora, python-sdk, qwen, self-hosted