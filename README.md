# disclose.io · Nuclei templates

Enrichment templates that turn a [Nuclei](https://github.com/projectdiscovery/nuclei) scan into a *disclosure workflow*: for every host you scan, resolve **who to report a vulnerability to** — via [lookup.disclose.io](https://lookup.disclose.io).

> These are **enrichment** templates. They report the responsible security-disclosure channel for a host (bug bounty, security.txt, VDP, PSIRT, national CERT). They do **not** detect a vulnerability on the target.

Part of [the disclose.io Project](https://disclose.io) — the open, vendor-neutral infrastructure for vulnerability disclosure.

---

## Templates

| Template | What it does |
|----------|--------------|
| [`http/osint/disclose-io-lookup.yaml`](http/osint/disclose-io-lookup.yaml) | For each scanned host, POSTs it to `lookup.disclose.io/api/lookup` and surfaces the resolved organization + disclosure contacts as an `info` finding. |

## Use it

Clone and point Nuclei at the directory:

```bash
git clone https://github.com/disclose/nuclei-templates disclose-nuclei-templates
nuclei -u example.com -t disclose-nuclei-templates/ -duc
```

Or wire it as a remote template source so `-update-templates` pulls it:

```bash
export GITHUB_TEMPLATE_REPO=disclose/nuclei-templates
nuclei -update-templates
nuclei -u example.com -t github/nuclei-templates/ -duc
```

For a larger scan, keep Nuclei's parallelism low. A lookup can take up to 45
seconds, and when the service is busy it answers `503` (the finding is then
missing from your results). Nuclei's default bulk size of 25 runs into that
quickly. Cap the hosts in flight with `-bs`:

```bash
nuclei -l hosts.txt -t disclose-nuclei-templates/ -bs 4 -rl 2 -duc
```

## Notes & caveats

- **Unsigned templates.** These templates aren't signed with ProjectDiscovery's key. `http` templates run normally without a signature; only `code`-protocol templates are ever *blocked* when unsigned. Nuclei v3.11.1 printed no unsigned-template notice for them (checked 2026-12-08); other versions may print one. `-duc` (disable update check) keeps runs quiet.
- **Keep the template's `User-Agent`.** Requests with other scanner user agents may be refused with `403`.
- **Route-aware output.** Findings include `routeSummary` plus the ordered `contactGroups` entity, relationship, route class, and contact values. Flat contacts remain extracted for compatibility.
- **The pipe is often the better tool.** If you're already producing scan output, [`dio-lookup`](https://github.com/disclose/dio-lookup) enriches it directly and **de-duplicates hosts first** (kinder to the rate limit): `nuclei -u example.com -jsonl | dio-lookup --nuclei`. Reach for the template when you want the disclosure contact **inline in your Nuclei findings**; reach for the pipe for large scans and automation.
- **Data egress.** Each scanned host is sent to lookup.disclose.io, which logs requests. For target lists under NDA, be aware of that before running across a whole scope.
- **Not affiliated with `projectdiscovery/nuclei-templates`.** This is a disclose.io-maintained set; consume it directly from here.

## License

MIT — see [LICENSE](LICENSE). A [disclose.io](https://disclose.io) project.
