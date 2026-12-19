---
title: 'Five dependency incidents I think you should know'
date: "2026-12-19T00:00:00+09:00"
url: "/blogs/incidents-dependencies"
description: "left-pad, event-stream, SolarWinds, xz and Shai-Hulud: what broke, what the teams changed, and what you can copy into your own project."
tldr: "When you install a package, you trust its maintainer, their account and their build server. These five incidents show how each one can fail, and what you can do to lower your risk."
image: "blogs/incidents-dependencies/image.svg"
credit: ""
thumbnail: "blogs/incidents-dependencies/thumbnail.svg"
categories:
- Security
- Incidents
- npm
classes:
- feature-mermaid
---

Okay, so this week my manager told me about the left-pad incident, where a tiny npm package broke builds across the JavaScript world in 2016.
I was surprised that one person could affect so many big companies just by deleting their own package.
And the package itself is only 11 lines of code, which is crazy.<!--more-->

So then I got an idea: why not list the most popular incidents that every software engineer should know, and see what we can learn from them?
That's how this series started.

Each part takes one topic and goes through the biggest incidents around it.
This is the first part, and the topic is dependencies, the code we install from other people.
So grab a coffee ☕ and let's start with the one that got me here.

---

**Series: Incidents software engineers should know**
- **Part 1 (this blog):** Dependencies
- Part 2: Bad deploys
- Part 3: Data loss and recovery
- Part 4: DNS, network and cloud
- Part 5: Security

---

## 1. left-pad (2016): the package disappeared

**The story.** So there was this developer named Azer Koçulu, who had an npm package called `kik`.
But there was already a messaging company called Kik, and they wanted that name.
npm gave it to them.

Koçulu was unhappy with that decision and couldn't do much about it, so they unpublished all 273 of their packages on March 22, 2016.

One of them was `left-pad`, which just adds characters to the left of a string, and that's it.
But Babel depended on it through another package, so `npm install` started to fail with 404 errors for thousands of projects around the world.

**The fix.** Another developer published a copy as version 1.0.0 within ten minutes.
Builds kept failing, since some packages asked for exactly `0.0.3`.
npm then restored 0.0.3 from a backup, and the [disruption lasted 2.5 hours](https://blog.npmjs.org/post/141577284765/kik-left-pad-and-npm).

**What npm changed.** A week later, npm [stopped authors from unpublishing](https://blog.npmjs.org/post/141905368000/changes-to-npms-unpublish-policy) a version older than 24 hours on their own.
The [current policy](https://docs.npmjs.com/policies/unpublish) also blocks it when other public packages depend on yours.

**What you can take from it.**

- A lockfile wouldn't have saved you here. It records which version to download, but the registry still has to have the file.
- If your team can't afford a blocked deploy, keep copies of your packages in a registry proxy such as Artifactory or Verdaccio.
- Check the standard library before you add a tiny package. JavaScript now has [`padStart`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/padStart).

---

## 2. event-stream (2018): the maintainer changed

**The story.** The next one is also about an npm package, called `event-stream`.
It's a helper for Node.js streams, which process data piece by piece (like reading a big log file line by line).
It had millions of downloads, but its maintainer, Dominic Tarr, no longer used it.
Then a user called right9ctrl offered to take over, and [Tarr said yes](https://github.com/dominictarr/event-stream/issues/116):

> he emailed me and said he wanted to maintain the module, so I gave it to him.

If you've ever been tired of an old side project, you'd probably have said yes too.

On September 9, right9ctrl added a clean dependency called `flatmap-stream`.
On October 5, a new version of it came out with malicious code, and fresh installs of `event-stream` picked it up.

The code only acted inside the build of Copay, a bitcoin wallet.
It added itself to the app and stole private keys from users who held more than 100 Bitcoin or 1,000 Bitcoin Cash.

**The fix.** Users traced an odd deprecation warning back to the package, and npm [removed the malicious versions](https://blog.npmjs.org/post/180565383195/details-about-the-event-stream-incident) on November 26.
By then, Copay had shipped the code in versions 5.0.2 through 5.1.0.

**What you can take from it.**

- Commit your lockfile and use `npm ci` in CI, so a new release can't slip in between two builds.
- Read the lockfile diff in a pull request, and ask about package names you don't recognise.
- Check who maintains a package before you add it. I'd worry about one tired person with a million users.

---

## 3. SolarWinds (2020): the build server was infected

With event-stream, a careful person could have found the bad code in the published package.
SolarWinds customers had a harder problem: the vendor's own source code was clean.

**The story.** SolarWinds sells Orion, a tool that companies and governments use to monitor their networks.
Attackers [got into its development environment](https://krebsonsecurity.com/2021/01/solarwinds-what-hit-us-could-hit-others/) in September 2019 and later put malware on the build servers.

That malware waited for an Orion build to start, swapped one source file for a version with a backdoor, and put the original back when the build finished:

```mermaid
graph LR
  A["Git repo<br/>(clean)"] --> B["Build server<br/>(file swapped here)"]
  B --> C["Signed with the<br/>real certificate"]
  C --> D["Customer update<br/>(backdoor inside)"]
```

SolarWinds then signed the result and shipped it as a normal update.
So the customers who did the right thing and kept their software updated got the backdoor 😬

**The impact.** SolarWinds first said up to 18,000 customers could have installed an affected version.
In May 2021 it [estimated](https://www.sec.gov/Archives/edgar/data/1739942/000173994221000076/swi-20210507.htm) that the attackers had hacked fewer than 100 of them.

**What SolarWinds changed.** It [rebuilt its build pipeline](https://kpmg.com/us/en/articles/2023/solarwinds-explainer.html) and added checks at each step, from code check-in to delivery.

**What you can take from it.**

- A signature proves who signed a file. It can't prove that the build was clean.
- Treat CI like production. Limit who can change the pipeline, and give each job only the secrets it needs.
- Use fresh, short-lived build machines if you can, so malware has no place to wait for the next build.

---

## 4. xz (2024): the helper was the attacker

This attack is a bit more complicated than the ones above, because the attacker mixed two methods.
They earned the maintainer's trust like right9ctrl did, and then hid the bad code in the release like the SolarWinds attackers did.

**The story.** So basically, xz is a compression tool that ships with most Linux systems, and one person, Lasse Collin, maintained it.
A contributor called "Jia Tan" showed up in 2021 and sent useful patches.
Other accounts, which [investigators suspect were fake](https://en.wikipedia.org/wiki/XZ_Utils_backdoor), pressured Collin to hand over more control.
Jia Tan became a maintainer.

Versions 5.6.0 and 5.6.1 then came out with a backdoor that targeted SSH servers.
Part of it sat in the repo, disguised as compressed test files.
The script that switched it on was only in the release tarball, so you couldn't find it by reading the code on GitHub.

**How it was caught.** Andres Freund, a Postgres developer at Microsoft, saw that SSH logins on his Debian machine used too much CPU.
A login that took 0.3 seconds now took 0.8.
He kept digging until he found the backdoor, and [posted it publicly](https://www.openwall.com/lists/oss-security/2024/03/29/4) on March 29, 2024.

**The fix.** Linux distributions went back to older versions, and most had only shipped the bad one in pre-release builds.
Ubuntu delayed its 24.04 beta by a week to rebuild all of its packages.

**What you can take from it.**

- Run stable releases on your servers, and keep beta versions for test machines. Most people on stable Linux versions never got the bad xz.
- Don't leave SSH open to the whole internet. Put it behind a VPN or allow only the IPs you need, because an attacker has to reach your SSH port to use a backdoor like this one.
- Run [`npm audit signatures`](https://docs.npmjs.com/cli/commands/npm-audit) in your project. It tells you how many of your packages have a verified record of the repo and build they came from, and fails if a signature doesn't match.

---

## 5. Shai-Hulud (2025): the attack spread by itself

This one is very dangerous, and it's not a simple one either, since it spreads like COVID: one infected package infects the next ones.

**The story.** There were two attacks, one week apart.

On September 8, attackers tricked one maintainer into giving up their npm login and published bad versions of 18 packages, including `chalk` and `debug`.
The code tried to [steal cryptocurrency](https://aws.amazon.com/blogs/security/defending-against-supply-chain-attacks-like-chalk-debug-and-the-shai-hulud-worm).

On September 15, a worm called Shai-Hulud appeared (yes, like the giant sandworms in Dune 🪱).
It ran as a `postinstall` script, which is a command that a package can run on your machine during `npm install`:

```mermaid
graph LR
  A["You install an<br/>infected package"] --> B["postinstall script<br/>steals your tokens"]
  B --> C["Worm finds<br/>an npm token"]
  C --> D["Publishes infected versions<br/>of your packages"]
  D --> A
```

It also [pushed the stolen secrets](https://www.wiz.io/blog/shai-hulud-npm-supply-chain-attack) to public GitHub repos, where anyone could read them.

**The fix.** GitHub, which owns npm, [removed more than 500 infected packages](https://github.blog/security/supply-chain-security/our-plan-for-a-more-secure-npm-supply-chain/) and blocked uploads that matched the worm.

**What npm changed.** GitHub announced required 2FA for local publishing, tokens that expire in days, and a push towards [trusted publishing](https://docs.npmjs.com/trusted-publishers), where CI publishes with a short-lived credential.
npm 12 also [blocks install scripts from dependencies](https://docs.npmjs.com/cli/v12/commands/npm-approve-scripts) by default, so you approve the ones you need.

**What you can take from it.**

- Don't leave long-lived npm or cloud tokens on your laptop or in CI. The worm could only steal what it found.
- If you did install an infected version, assume the attacker has your tokens, and replace them. Deleting the package isn't enough.

---

## AI and bots change how you ship

We all got AI tools to help us ship faster. Guess who else got them 😅

In August 2025, attackers published infected versions of Nx, a popular build tool on npm.
The install script [tried to use AI tools](https://nx.dev/blog/s1ngularity-postmortem) like Claude and Gemini on the developer's own machine to look for secrets.

And your visitors? Many of them aren't human either.
Wikimedia, which runs Wikipedia, found that [at least 65% of its most expensive traffic](https://diff.wikimedia.org/2025/04/01/how-crawlers-impact-the-operations-of-the-wikimedia-projects/) came from bots.

When you ship a feature, assume that both humans and bots will use it, and that a bot may be controlling a real user's browser or account:

- Check permissions and validate input on the server, since a bot can skip your UI and call the API.
- Add rate limits, and think about what happens if someone calls your endpoint 1,000 times a minute.
- Ask for an extra confirmation before risky actions, like deleting data or sending money.
- Give AI agents their own limited access instead of your full account.
- If you don't want bots on your site, block them at the firewall or CDN. A `robots.txt` file only asks bots to stay away, and bad ones ignore it. Cloudflare even has [AI Labyrinth](https://blog.cloudflare.com/ai-labyrinth/), which sends crawlers that ignore your rules into a maze of AI-generated pages 😄

---

## Conclusion

After reading all this, I got curious and ran `npm install express` in an empty folder.
I asked for one package and npm gave me 65 (thanks, I guess? 😅).
So now I'm trusting the people behind all 65, and I haven't written a single line of code yet.

I'm not going to stop using npm, and you don't have to either.
But here's what I'm taking from these five incidents:

- **Know what you install.** Run `npm explain <package>` to see why a package is in your project.
- **Add fewer packages.** Check the standard library first.
- **Lock your versions.** Commit the lockfile and use `npm ci` in CI.
- **Wait a few days before you take a new version.** `min-release-age=7` in `.npmrc` does this on recent npm versions, but lower it when you need an urgent security fix.
- **Block install scripts you don't need.** npm 12 does this by default for dependencies.
- **Protect your CI and your tokens.** Use short-lived tokens, and give each job only the access it needs.
- **Build for humans and bots.** Assume both will use whatever you ship.
- **Support the maintainers you depend on.** Two of these five attacks started with a maintainer who was working alone.

That's it for Part 1!

All the trouble here came from other people's code.
In Part 2, we break things ourselves 🔥
Remember the day in 2024 when airport screens turned blue and 8.5 million Windows machines crashed?
One bad update did that, and we'll start there.

Thanks for reading till here!
If I got something wrong, or your favourite incident is missing, feel free to reach out 🤗
