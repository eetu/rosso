# rosso

A self-hosted feed reader that tells you which of the 200 unread items are worth your
time. A language model on your own network does the judging, so your interests never go to
an AI service.

## What you can do with it

- **Start with the best of it.** Describe in plain words what you want to read. The
  *interesting* view then holds the unread items that fit, best first.
- **Decide from a summary.** Each item gets two sentences that say what it reports.
- **Read a story once.** When five feeds carry the same news, the list shows one of them
  and links the rest.
- **Catch up in the morning.** A daily digest sums up the day before.
- **Read it all in one place.** When a feed publishes only a teaser, rosso fetches the
  article itself.

Feeds are polled around the clock, whether or not the page is open. The model is
optional. While it is switched off, or if you never set one up, rosso is an ordinary feed
reader.

[Using rosso](docs/using-rosso.md) describes all of this, with the keyboard shortcuts.

## Try it

You need Rust, Node 26, [just](https://just.systems) and
[bacon](https://dystroy.org/bacon/).

```sh
just install
cp backend/.env.example backend/.env
```

Open `backend/.env` and point `ROSSO_OLLAMA_URL` at your [Ollama](https://ollama.com), or
remove the line to go without a model. Then start rosso and open http://localhost:5173:

```sh
just dev
```

The example configuration has no sign-in, so use it only on a network you trust.

## Host it

CI publishes `ghcr.io/eetu/rosso:main` for arm64. The container has no sign-in of its own
and depends on a reverse proxy for it, so read [Hosting](docs/configuration.md#hosting)
before you expose it. rosso is made for one person, so everyone who gets in shares the
same feeds and read marks.

## More

- [Configuration](docs/configuration.md): hosting, and every setting
- [SECURITY.md](SECURITY.md): what rosso defends against, and what it doesn't
- [CLAUDE.md](CLAUDE.md): how the code is organised, and how to work on it
