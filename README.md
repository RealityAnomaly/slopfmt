# slopfmt

*The next revolution in vibe-based computing.*

A [binfmt_misc](https://docs.kernel.org/admin-guide/binfmt-misc.html) interpreter
that executes text and markdown documents by sending them to an LLM.

```console
$ echo "write a program that gives you a simple guide to taking bong hits" > bonghits.txt
$ chmod +x bonghits.txt
$ ./bonghits.txt
=== THE SIMPLE GUIDE TO BONG HITS ===

Step 1: Check your local laws
   Legal where you are? Great. If not, the guide ends here. Go drink water.

   [press Enter to continue...]

Step 2: Prep the bong
   Fresh water, just above the downstem. Not a swimming pool.

   [press Enter to continue...]
```

The document is the system prompt. The arguments are the user prompt; with no
arguments, stdin is used if it is piped, otherwise `Run.`

```console
$ printf 'Translate the input into French.\n' > translate.md
$ chmod +x translate.md
$ ./translate.md hello world
$ echo "good morning" | ./translate.md
bonjour
```

## Install

```sh
sudo install -m755 slopfmt /usr/local/bin/slopfmt
sudo install -m644 slopfmt.conf /etc/binfmt.d/slopfmt.conf
sudo systemctl restart systemd-binfmt
```

Without systemd:

```sh
echo ':slopfmt-txt:E::txt::/usr/local/bin/slopfmt:' | sudo tee /proc/sys/fs/binfmt_misc/register
echo ':slopfmt-md:E::md::/usr/local/bin/slopfmt:' | sudo tee /proc/sys/fs/binfmt_misc/register
```

Every executable `.txt` and `.md` file on the machine is now a program.

## Configure

| Variable          | Default                                                                 |
| ----------------- | ----------------------------------------------------------------------- |
| `SLOP_URL`        | `https://api.anthropic.com/v1` if `ANTHROPIC_API_KEY` is set, else `https://api.openai.com/v1` if `OPENAI_API_KEY` is set, else `http://localhost:11434/v1` (Ollama) |
| `SLOP_API`        | `anthropic` if the URL is `anthropic.com`, else `openai`                |
| `SLOP_KEY`        | `ANTHROPIC_API_KEY` or `OPENAI_API_KEY`, by API                         |
| `SLOP_MODEL`      | `claude-opus-5-5` for `anthropic`; required for `openai`                |
| `SLOP_MAX_TOKENS` | `16000` for `anthropic`; not sent for `openai` unless set               |

`openai` is the OpenAI-compatible `/chat/completions` API.
`anthropic` is the Claude Messages API.

```sh
export ANTHROPIC_API_KEY=sk-ant-...                      # Claude
export SLOP_MODEL=llama3.2                               # Ollama
export SLOP_URL=http://localhost:1234/v1 SLOP_MODEL=...  # LM Studio
```

## Remove

```sh
echo -1 | sudo tee /proc/sys/fs/binfmt_misc/slopfmt-txt /proc/sys/fs/binfmt_misc/slopfmt-md
sudo rm /etc/binfmt.d/slopfmt.conf /usr/local/bin/slopfmt
```
