# Stored-gzip animation JSON candidate — transport boundary

This A-only candidate changes lib/resources.ts only. It adds the exact logical
player/animation.json → preview/player/animation.json.gz mapping and shares the
existing stored-model gzip transport. The original4,908,797B raw JSON remains
unchanged. Logical catalog animation_url stays player/animation.json. There is
no player/config/program/API/timer/deadline change and no new framework.

The original model condition .moc3.gz is preserved exactly and unioned only with
the one new JSON preview. Other .json files do not enter the stored-gzip path.
Content type follows the logical resource, keeping application/json for this
JSON and the existing application/octet-stream fallback for model binaries.

| Actual representation | Content-Encoding | Content-Length | Worker entry | Whole-GET response.json() input |
| --- | --- | --- | --- | --- |
| Stored gzip; client accepts gzip | gzip; Vary Accept-Encoding | Copy upstream length only when it has no Content-Encoding, otherwise omit | Existing marker stripped; encodeBody manual returns compressed stream | Fetch HTTP decoding yields original JSON bytes |
| Stored gzip; client requires identity | None; Vary Accept-Encoding | Omit upstream compressed length/range/etag | Existing DecompressionStream; no manual-gzip marker | Worker-decoded original JSON bytes |
| Preview404 or quality=original | Original raw representation | Existing raw-path rule | Existing same-revision raw fallback | Original JSON bytes |

Existing resources.ts138–143 excludes compressed Content-Length during Worker
decompression and excludes an upstream HTTP-encoded length when Content-Encoding
exists. It does not calculate a decoded length. These conditions remain exact.
Range and its raw404 fallback retain existing model behavior; normal whole JSON
GET has no Range. Manual encoding does not compress: it stops stored gzip bytes
being treated as raw data for a second compression at the final Worker boundary.
worker/index.ts26–34 is unchanged.

GitHub fetch still requests Accept-Encoding identity. As with existing stored
models, the preview file is an opaque gzip object. Source inspection establishes
branch rules, not actual future upstream/wire headers. HTTP content encoding is
separate from the gzip file and from local gzip evidence archives.

Current QA observers explicitly request identity. That branch still delivers
4,908,797 original application bytes from Worker to observer; stored gzip reduces
the GitHub→Worker resource body without claiming a smaller identity last leg.
A gzip-accepting normal browser can receive the gzip representation and decode
it automatically before response.json(). No observer header changes here.

Revision validation, quality=original, immutable/cache policy, Accept-Encoding
parser, fetch options,404-only fallback, errors, status, Range and outgoing header
conditions stay intact. No extra fetch/retry beyond existing404 fallback is added.

No gzip generation, compression/decompression, compiler, tests or helper ran.
D/C/current QA bindings are untouched. Adoption is deferred until root completes
D80/C929 P27 QA. This candidate neither identifies prior failures nor promises
future request or playback success.
