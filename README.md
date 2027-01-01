# lb-mapper

[![CI](https://github.com/hakulab/listenbrainz-auto-mapper/actions/workflows/ci.yml/badge.svg)](https://github.com/hakulab/listenbrainz-auto-mapper/actions/workflows/ci.yml)
[![Coverage](https://codecov.io/gh/hakulab/listenbrainz-auto-mapper/graph/badge.svg)](https://codecov.io/gh/hakulab/listenbrainz-auto-mapper)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Map unlinked [ListenBrainz](https://listenbrainz.org/) listens to [MusicBrainz](https://musicbrainz.org/) recordings and clean up listens that remain unmatched after research and final review.

## How it works

The shared [map-listens skill](.agents/skills/map-listens/SKILL.md) runs in Codex or Claude Code. Python handles API operations and records, while the coordinating assistant researches recording identity and reviews the decisions.

1. Collect the requested number of recent unlinked listens, preserving source metadata.
2. Group repeated recording MSIDs and gather candidates from LB Labs and MusicBrainz.
3. Recover missing matches with verified aliases, localized titles, and catalog queries.
4. Review every decision, applying the [classical substitution criteria](.agents/skills/map-listens/SKILL.md#check-recording-identity) when considering another performer. Consider deletion only when an independent MusicBrainz search and final review find no acceptable recording.
5. Apply authorized actions. Linking preserves submitted metadata. Once ListenBrainz accepts a deletion request, the listen is scheduled for removal. Ask for a later check if you also want confirmation that it was removed.

Large history scans use the official ListenBrainz export API. Snapshots, candidate searches, review evidence, and execution results are saved under the ignored `runs/` directory. Successful searches can be resumed without repeating requests.

## Requirements

- Nix with flakes enabled, providing pinned Python and uv through the development shell
- Codex or Claude Code
- A [ListenBrainz API token](https://listenbrainz.org/settings/)

## Setup

```bash
git clone https://github.com/hakulab/listenbrainz-auto-mapper.git
cd listenbrainz-auto-mapper
nix develop
uv sync --locked
cp .env.example .env
# Set LB_USER and LB_TOKEN in .env
```

## Usage

From the repo root, ask Codex to use `$map-listens` and specify the number of unlinked listens. Claude Code exposes the same skill as `/map-listens`:

```text
$map-listens collect and process 5000 unlinked listens
/map-listens 5000
```

The count is the number of listen occurrences, so repeated tracks can yield fewer distinct mapping decisions. The assistant handles final review. State whether it may submit mappings and delete unmatched listens, or whether you want a proposal first.

For direct CLI use, the skill lists each command with the inputs it expects. The execution helper validates a plan by default and requires `--apply` to mutate the account.

## Development

See [AGENTS.md](AGENTS.md) for contributor instructions and verification commands.

## License

Copyright (c) 2026 [Hakula](https://hakula.xyz). Licensed under the [MIT License](LICENSE).
