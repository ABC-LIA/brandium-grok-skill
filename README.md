# Brandium: the brandium-workflow skill for Grok

Brandium is a professional application for brand strategy, naming screens, campaigns, unit economics, spend decisions and test design. This repository holds its Grok skill, `brandium-workflow`, used by Brandium Bot. The skill tells Grok when to use Brandium and how to work with the Brandium connector. The Brandium method itself is not in this repository. It runs on the Brandium method server, a licensed method server, so the method stays current without you reinstalling anything.

Using Brandium needs a Brandium licence. Get one at [brandium.pro](https://brandium.pro). Your licence key arrives by email with the setup steps.

Name screening is preliminary and does not establish legal clearance or availability. Check trade marks with the relevant trade-mark office or a qualified adviser before relying on a name.

## What's in this repository

```
skills/brandium-workflow/SKILL.md   the brandium-workflow skill, thin setup version 0.1.2
README.md                           this setup guide
LICENSE                             terms for this repository
assets/icon.png                     the Brandium icon (256 x 256)
assets/icon-dark.png                the same icon for dark backgrounds
.gitignore
```

## What you need

- A Brandium licence key, from [brandium.pro](https://brandium.pro).
- A Grok account. Grok Bot needs a Grok plan that includes Bots. On grok.com, the connector and skill can also be added to a chat directly.
- About five minutes to connect Brandium and add the skill.

Never paste your licence key into a chat. Enter it only in the connector's key field.

## 1. Add the Brandium connector

Templates and skills do not carry connectors or keys, so you connect the server yourself:

1. Open your connectors settings (on grok.com: **Connect Apps**, then **Add MCP Server**; in Grok Bot, the Bot's connector settings).
2. Name: `Brandium`
3. Server URL: `https://method.brandium.pro/mcp`
4. Add an HTTP header:
   - Key: `Authorization`
   - Value: the word `Bearer`, one space, then your licence key, all on one line. Enter it from your licence email; never type it into a chat.
5. Save the connector.

On Grok Business or Enterprise, an admin may have to add a custom connector first.

## 2. Add the skill

Open `skills/brandium-workflow/SKILL.md` and copy its whole contents, including the three lines at the top between the `---` markers. In Grok, open **Skills**, then **New Skill**, name it `brandium-workflow`, paste the description from the top of the file into Description, and paste the skill text into Instructions.

If you added Brandium Bot from its template link, the skill is already included; you only need to connect the server.

## 3. Use it

Ask a question about brand strategy, naming screens, campaigns, unit economics, spend decisions and test design. Brandium works through its method server and shapes the answer for your review.

On plans where connectors are attached per chat, start each chat by adding Brandium: **+ > Connectors > Brandium**, or **+ > Skills > brandium-workflow**.

## What the connector sends

The connector receives the tool selected and the arguments your assistant sends, such as brand names, domains, social handles, figures and currency pairs. The server does not keep a prompt history. Audit and lookup logs are kept for 12 months. See [brandium.pro/privacy](https://brandium.pro/privacy).

## Disclaimer

Name screening is preliminary and does not establish legal clearance or availability. Check trade marks with the relevant trade-mark office or a qualified adviser before relying on a name.

## Support

Support: [brandium.pro](https://brandium.pro) or support@federatedintel.ai.
