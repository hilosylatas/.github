<picture>
  <source media="(prefers-color-scheme: dark)"
          srcset="https://github.com/user-attachments/assets/ab285f4d-267e-44eb-b246-27c750a1e705">
  <img alt="Hilos y Latas: two tin cans joined by a string"
       src="https://github.com/user-attachments/assets/d7683f51-06af-4742-add7-e76fef70e9aa"
       width="480">
</picture>

# Hilos y Latas

**Hilos y Latas** ("strings and cans") is the missing connector for iMessage so your AI agents can work with your text messages as they do with your email. It runs on your Mac, and works with any agent that supports [MCP](https://modelcontextprotocol.io).

Hilos y Latas is designed with a security-first mindset because text communications are more personal than email. With your permission, it can read and send iMessage, SMS and RCS, including group chats with Android users. 

> **Status: early development.** All three parts work together today, but the design is still evolving.

## The parts

- **[lata](https://github.com/hilosylatas/lata)** (the can) runs on your Mac. It reads your messages and contacts, and decides what agents may see and send.
- **[hilo](https://github.com/hilosylatas/hilo)** (the string) lets agents in the cloud reach lata through an encrypted relay.
- **[etiqueta](https://github.com/hilosylatas/etiqueta)** (the label) is a web app you run on your iPhone to approve certain requests from an agent, such as allowing a new message sender or recipient.

All three are open source, and you can host everything yourself.

## What agents can do

- **Reading:** by default, agents see texts only from your contacts. If someone else messages you, the agent only sees the arrival of a message unless you allow that sender.
- **Sending** is off unless you enable it. When enabled, agents can reply once when someone you know writes. Anything else needs your approval, unless you've allowed the recipient.

> [!WARNING]
> Anyone who can text you can put words in front of your agent. See what lata [does and doesn't protect against](https://github.com/hilosylatas/lata/blob/main/docs/privacy-and-security.md).

## Get started

- **For an agent on your Mac:** [set up lata](https://github.com/hilosylatas/lata/blob/main/docs/setup.md).
- **For an agent in the cloud:** [set up hilo](https://github.com/hilosylatas/hilo/blob/main/docs/setup.md), which starts lata for you.

In either case, you need a Mac that stays on and signed in to Messages.

---

Not affiliated with or endorsed by Apple. iMessage is a trademark of Apple Inc.
