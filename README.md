# chavruta-corr

Computer-suggested correlations (hypothesis layer) between Chavruta reader units, from multilingual-e5-small embeddings.

- Units: 161,660
- Links: 1,286,527 (top-8 per unit, cosine >= 0.92)
- Shards: 64 JSONP files, data/corr/NN.js, shard = crc32(utf8(uid)) % 64
- Index: data/corr/index.js (slug and book-name tables)

Each file calls window.__D("corr/NN", {...}), the same loader format as chavruta-app.
Edge format: [uid, slug_idx, nid, book_idx, score]. Contains unit IDs, numeric indices and scores only - no passage text.
All links are hypotheses, not explicit references.
