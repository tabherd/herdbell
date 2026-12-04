# Herdbell

A herd bell is hung on an animal so the herder can hear where it is and what it's doing without watching it. Herdbell does that for coding agents.

Most programs that run coding agents keep what each agent is doing to themselves: whether it's working, waiting for your approval, or done. A **bell** is a program, or a plugin inside one, that says so, in a few small files that any other program can read, and says how to go to a thread, send it a prompt or stop it. [Tabherd](https://github.com/tabherd/tabherd), the dashboard for coding agents, reads them, and shows each thread exactly.

[SPEC.md](SPEC.md) is the format: where a bell writes, what it writes, and the hooks it runs.

## Bells

| Bell | For | Status |
|---|---|---|
| [Herdbell Editor](https://github.com/tabherd/herdbell-editor) | Zed's agent, and the agents Zed runs | Planned |

## Readers

| Reader | |
|---|---|
| [Tabherd](https://github.com/tabherd/tabherd) | Planned |

## License

The format is licensed under [Creative Commons Attribution 4.0](LICENSE), so anyone can implement it, in any program, under any licence.
