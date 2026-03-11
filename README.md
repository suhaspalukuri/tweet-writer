# Tweet Writer

A Claude skill that writes high-performing tweets and threads for Twitter/X. Gives you 3 options every time so you can pick the one that fits.

## Installation

### Recommended (clone directly into Claude skills directory)

```
mkdir -p ~/.claude/skills
git clone https://github.com/yourusername/tweet-writer.git ~/.claude/skills/tweet-writer
```

### Manual install

```
mkdir -p ~/.claude/skills/tweet-writer
cp SKILL.md ~/.claude/skills/tweet-writer/
```

## Usage

In Claude Code, invoke the skill:

```
/tweet-writer

[your topic or idea here]
```

Or just ask Claude directly:

```
Write a tweet about [topic]
Make a thread about [topic]
Help me post about [topic]
```

When you give a topic without specifying the format, the skill will ask:
> "Do you want a single tweet or a thread?"

## Overview

Writes tweets in a **casual and witty** or **inspirational** tone. No corporate speak. No hashtag dumps. No em dashes. Just tweets that sound like a real person wrote them.

Every request produces **3 labeled options** with character counts so you can choose or mix and match.

## What It Writes

### Engagement Hooks
Tweets designed to stop the scroll and get replies or retweets.

| Formula | Example |
| --- | --- |
| Unpopular opinion | "Unpopular opinion: [thing everyone secretly agrees with]" |
| Hot take | Bold claim upfront, one sentence to back it up |
| Contrast | "Everyone says X. The truth is Y." |
| Question | Ends with something easy and direct to answer |
| Fill in the blank | "The best [topic] advice I ever got: ___" |

### Threads
Value-packed threads that build authority and grow followers.

- Hook tweet that works standalone
- One clear idea per tweet
- Closing tweet with a real call to action
- Max 8 tweets by default

### Promoting Content and Products
Gets clicks and signups without sounding like an ad.

- Leads with the result the reader gets
- Uses curiosity gaps and story angles
- Avoids "Excited to announce" and feature lists

## Writing Rules

| Rule | Detail |
| --- | --- |
| No em dashes | Use a period or line break instead |
| No hashtag dumps | Max 1 to 2 hashtags, only if they add context |
| No emoji overload | 0 to 1 emoji per tweet |
| 3 options always | Never just one tweet |
| Character count | Every option shows 📊 X/280 |
| Simple words | Write how people actually talk |

## Before and After

**Before (AI-sounding):**

> Excited to share that I've just launched my newsletter on productivity! In today's fast-paced, ever-evolving landscape, it's more crucial than ever to leverage the right systems and frameworks to ensure you're maximizing your potential. Check it out!

**After (Tweet Writer):**

> Most productivity advice is just repackaged guilt.
> My newsletter covers what actually works.
> Link in bio.

## Version History

- **1.1.0** - Added "ask tweet or thread first" step, removed em dashes, simplified language
- **1.0.0** - Initial release

## License

MIT
