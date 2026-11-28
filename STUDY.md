# Local documentation workflow

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
zensical serve
```

Open http://localhost:8000. Build with `zensical build`.

The numbered Markdown files are placeholders, not actual lecture titles. Update the title in the page and the corresponding label in `zensical.toml` as needed. The navigation groups of ten are convenience groups, not official course sections.

Keep raw course transcripts in a local-only copy of this project unless you have permission to redistribute them. Do not push transcript content to a public repository or deploy it to a public site. No Pages deployment is configured.
