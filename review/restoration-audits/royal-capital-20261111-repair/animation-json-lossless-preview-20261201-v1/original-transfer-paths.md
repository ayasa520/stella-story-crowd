# Worker animation / ordinary player data path — offline facts

Observed D HEAD 80eec5ff02d7eb1017cd71947b52e99592a9a6a0, canonical C HEAD 92973bb9fb534615e850f7430c005a0e51221378 by local Git metadata files only. No production request, CLI, browser, media or formal write ran.

The exact `/api/player-preview` literal/route was not found in canonical app/lib/public/worker or dist/server. The earlier normal P27 POST is `/api/player/prepare`; S6 initially called `/api/catalog` and `/api/state?sceneId=10010001` and never reached a prepare POST. `/api/preview` is a separate document-upload legacy route. No live request was sent to resolve this naming difference.

## Animation request: observed bytes and timeout

S6 proxy000007 requested `/player-assets/animation.json?revision=80eec5ff02d7eb1017cd71947b52e99592a9a6a0`, with forwarded `accept-encoding: identity`. Original entry epoch1796133117674 and error epoch1796133162717 span45.043s; original error is `TimeoutError: The operation was aborted due to timeout`. Its45,000ms AbortSignal is created in S6 server.mjs126–127. Source/provider body limits remain33,554,432B per response and134,217,728B total.

Actual D `assets/player/animation.json` is4,908,797B, SHA256 a8d4ff6b24b9a545a0d20d5a234c7f4ed59afbee815fb3fafab81e3d1c74bd40, containing304 models. The retained `000007.partial-error-body.gz` is79,764B SHA256 bd13ff3d04e62aefc0172cfa8263ce4a16473fb2940a09b41c7826ff3fb69091; its decoded3,373,664B SHA256 e750147aa81389cd246b0f4e40900eda78a0b49d19239968e1d97348d0df1d7c equal the first3,373,664 bytes of that local80e asset exactly. This retained prefix covers68.7269%;1,535,133 asset bytes are outside it. These are actual Node-read application bytes. The gzip is an evidence archive and does not establish HTTP encoding or socket/wire byte counts.

S6 server.mjs125–128 awaits fetch, then buffers the whole body in boundedBody. That collector47–64 preserves returned chunks on failure; the proxy records response status/headers only134–137, after the whole read succeeds, and forwards to the browser only158. Therefore actual body progress occurred at the observer, but this attempt has no persisted response status/header object, header-return time, first/last chunk time or per-chunk offsets. The partial body was not forwarded as a successful resource.

## Canonical asset flow and compression boundary

`app/player-assets/[...path]/route.ts` calls `assetResponse('player/'+path,request)`. For this request resources.ts93–106 validates the immutable revision and directly fetches:

`https://raw.githubusercontent.com/ayasa520/stella-story-crowd/80eec5ff02d7eb1017cd71947b52e99592a9a6a0/assets/player/animation.json`

The Worker upstream headers explicitly request identity. This direct asset fetch has no AbortSignal/deadline or publicSource retry helper. animation.json does not match previewAssetMember74–83; no JSON or JSON.gz preview/sibling exists locally. The route constructs application/json, immutable revision/cache metadata and a sanitized header set; it copies content-length only when upstream has no content-encoding, and streams upstream.body at148–149 without reading/normalizing the JSON. Post-return body errors are outside the route's initial await/catch coverage.

The special stored-gzip path129–148 applies to preview .moc3.gz models. Only that path sets X-Stella-Precompressed:gzip; worker/index.ts26–34 reapplies encodeBody:manual at the entry boundary. Animation JSON does not enter that model path. There is no explicit JSON CompressionStream/gzip here. Any actual HTTP representation for failed000007 remains unknown because its headers were not retained.

## Ordinary player prepare data flow

`app/api/[...path]/route.ts` dispatches POST `player/prepare` into studioPost. boundedBody(server.ts14–25) admits a JSON object up to2,000,000 request bytes. studio-api.ts142–173 concurrently loads the exact-base full section snapshot and studio asset catalog, projects the normal full program, reads the motion index, resolves before, and returns Response.json through server.ts4. It does not fetch the full animation.json table. There is no explicit response gzip, outgoing body clock or Content-Length in this JSON helper.

Snapshot reads use immutable raw GitHub manifest/native/review data; cloudflare groups up to6 scenes per GraphQL readBatch, with at most5 active scene readers (studio-native.ts37–109). readBatch(repository.ts56–85) fetches api.github.com/graphql, consumes JSON, and falls back to same-revision raw reads only for missing/truncated blobs. No explicit AbortSignal is set on that GraphQL fetch. Ordinary raw read/publicSource.ts8–18 has25,000ms per attempt and at most2 attempts for transport/body failures, with a failure-only console warning. These are existing internal policies; no evidence identifies which stage delayed a particular response.

The studio asset catalog uses raw assets/preview/catalog.json with a25s fetch signal, or its existing404 full-catalog fallback (resources.ts27–38); the motion index uses publicSource on assets/player/motion_states.json. Local file sizes: manifest4,474,158B; full asset catalog4,666,751B; preview catalog1,099,290B; motion states2,015,784B. These are source-file sizes, not response transfer sizes.

S6 actually completed catalog200 with353,931B and state200 with753,219B. Their retained native Fetch header views contain application/json and private,no-store, with no content-encoding/content-length fields. For comparison only, prior complete P27421 response was968,243B with137nodes/138edges; that historical size is not substituted for the failed80e POST, whose full body was not retained.

## Narrow observability changes to review next

1. In the next A-only S6 server revision, immediately after126–127 fetch resolves and before128 boundedBody, persist native status/header view, epoch/monotonic boundary and request identity. In boundedBody47–64 persist each already-returned chunk's offset/bytes/read-returned monotonic boundary, and bind the existing partial archive ref to the same transport-error record161–164. Preserve the one original fetch,45s signal, raw bytes and original error.
2. For Worker-side correlation, resources.ts106 can record scalar dispatch/returned-header facts (revision/member/status/content-encoding/content-length) and132–149 can record the chosen response representation/return boundary without consuming or replacing upstream.body. Such logs cannot claim body EOF or wire timing. Existing failure diagnostics alone do not cover a later streamed body failure.
3. For ordinary POST, existing public-source.ts12–16, repository.ts65–70 and studio-api.ts145/168/172 are the narrow before/headers/body-or-JSON-complete/response boundaries. Existing logs lack request correlation, successful upstream stage clocks and actual serialized response byte counts. Worker tail has not been collected for this attempt.

No cause is assigned to GitHub, Cloudflare, network, cache or installation. No timeout, body cap, request, program, revision or compression policy was changed. These facts locate the current evidence gaps and do not accept playback.
