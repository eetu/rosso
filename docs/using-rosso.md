# Using rosso

## Add feeds

Paste a feed's address, a site's address or just a host name such as `example.com` into
the add-feed box. If the page isn't a feed, rosso looks for the one it links to. The new
feed has items in it right away.

To bring feeds over from another reader, choose *import opml* in settings. *export opml*
writes yours to a file.

Right-click a feed to refresh it, to stop summarising it, or to unsubscribe.
**Unsubscribing deletes the feed's items, starred ones included.**

## Get the good ones first

Open settings and describe what you want to read, and what you don't:

> rust, sqlite, self-hosting, embedded linux. not crypto, not startup drama.

Every item then gets a score from 0 to 100 for how well it fits. Unread items that reach
the *interesting at* number appear in the **interesting** view, best first. Without a
description there are summaries but no scores, and no such view.

Press thumbs up or down on an item when the score is wrong. rosso shows the model your
latest thumbs as examples when it scores new items. When you edit the description, all
the items are scored again, but their summaries are kept.

Items about the same story collapse into one row, and the reader lists the others. Raise
*same story at* if rosso merges different stories. At 1 it merges nothing.

The **digest** sums up the day before. It is written at the hour you set, in UTC, and
skipped on days with fewer than three items.

## Read

| Key | Does |
|---|---|
| `j`, `k` | Next, previous |
| `o` | Open the original |
| `c` | Open the discussion |
| `m` | Mark read or unread |
| `s` | Star |
| `Esc` | Close |

When a feed gives only a teaser, rosso fetches the linked page and keeps the article. It
works through these in the background, and fetches one at once if you open it first. Some
sites refuse, and you then get the teaser. If a site blocks rosso but not other programs,
pick another name for rosso to use under *Feed details…* in the feed's menu.

Sites such as Hacker News and Lobsters publish only links. rosso shows the discussion as
a link next to the article.

## Keep or delete

rosso keeps everything until you set *keep read for* to a number of days. Read items
older than that are then deleted, except the starred ones and those in a digest.
