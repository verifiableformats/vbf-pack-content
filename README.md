# content

Posts and channels of a team that makes content, from idea to published, for the
[Verifiable Build Format](https://verifiableformats.org/vbf/). It is a domain pack: it brings the records of the area
and the rules content teams keep, and builds on the [app](https://github.com/verifiableformats/vbf-pack-app) and
[workspace](https://github.com/verifiableformats/vbf-pack-workspace) interface packs
([Packs](https://verifiableformats.org/vbf/specification/v0/packs)).

| Kind              | Fields                                                                                        |
| ----------------- | --------------------------------------------------------------------------------------------- |
| `content:Post`    | `title`, `channel`, `status`, and optionally `owner`, `due`, `publish_at`, `link`, `notes`, `tags`. |
| `content:Channel` | `name`, and optionally `network` and `handle`.                                                |

A post's `status` is `idea`, `writing`, `review`, `scheduled` or `published`. `due` is the day the draft is due, and
`publish_at` the date and time it goes out.

Its rules keep a panel trustworthy: a post goes out on a channel the team has, a scheduled or published post has the
day it goes out, a published post has its link, channels have distinct names, and the tables, boards and calendars of
posts show only fields posts have, lanes of real statuses and dates that are dates.

[`examples/pass/content-panel.vbf.json`](examples/pass/content-panel.vbf.json) is a whole content panel: counts, a
pipeline board whose cards move by status, a calendar of what goes out, a searchable table, and forms to add, edit and
remove a post.

## Use it

A VBF file names the pack, at an exact version, in `uses`:

```json
{ "$schema": "vbf/0", "uses": ["app@0.1.0", "workspace@0.1.0", "content@0.1.0"] }
```

It depends on `core@0.1.0`, `app@0.1.0` and `workspace@0.1.0`. The
[verifier](https://github.com/verifiableformats/verifier) checks a file with it:

```sh
verify check content-panel.vbf.json --pack <core> --packs <folder with the packs>
```

## Problems

Each problem has a code that does not change and at least one example in [`examples/fail/`](examples/fail) that must
fail with it. `content.post.link` is a good practice: a person may waive it for one post, with a record.

| Code | The problem |
| ---- | ----------- |
| `content.shape` | A post or a channel does not have the fields of its kind. |
| `content.post.channel` | The post is for a channel the file does not have. |
| `content.post.date` | The post is scheduled or published without the day it goes out. |
| `content.post.link` | The post is published without its link. |
| `content.channel.name` | Another channel has the same name. |
| `content.view.field` | The view names a field posts do not have. |
| `content.view.lane` | A lane is for a status posts do not have. |
| `content.view.date` | The calendar places posts on a field that is not one of their dates. |

## Check the pack

With the verifier's `verify` command on the path, Node.js 20 or later, and a folder holding the packs it is checked
with (`core`, `app` and `workspace`):

```sh
PACKS=../packs node tools/check.mjs
```

It runs every example in [`examples/cases.json`](examples/cases.json) and confirms that every rule has a problem above
and an example that fails with it. CI does the same with the versions pinned in
[`.github/workflows/check.yml`](.github/workflows/check.yml).

## License

[Apache 2.0](LICENSE).
