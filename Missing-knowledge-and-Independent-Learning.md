# The knowledge we were missing
A few of us hadn't built file uploads for a web application before, and we were missing knowledge in three areas: 


- **Where files should live.** Our first instinct was to keep images close to our data, but we didn’t know how object storage works or why it’s the usual choice. Object storage (S3, Cloudflare R2) keeps files as objects identified by keys in a bucket, outside the database. The database stores only a link, and browsers download the image directly from the storage provider instead of through our API. We also didn’t know that R2 implements the S3 API, which means it can be used through AWS’s own boto3 library, or that R2 charges no egress fees. That second point matters for our platform which will require storing a lot of image and video media.
- **That uploaded files can’t be trusted.** We assumed the file type sent by the browser (Content-Type: image/png) described the file. That value is set by the client and can be anything. We didn’t know how to check what a file actually contains. We also didn’t know about decompression bombs, which are small image files that declare huge dimensions and use gigabytes of memory when decoded, which could cost enormous amounts of money in monthly R2 bills.
- **How to enforce a size limit safely.** Checking len(content) after reading the upload means the whole file is already in memory, so an attacker could send a huge file and exhaust the server’s memory before the size is even checked.

# How we acquired the knowledge
We learned this step by step while building issue #52 (upload and delete a profile picture).

- Before implementing anything, we compared storing images in PostgreSQL with object storage and chose Cloudflare R2. We read the R2 documentation on S3 API compatibility and the boto3 documentation to configure a client with a custom endpoint. This produced the first working upload (commit 4856014) and the upload/delete routes (413c123, c48ca1d).
- While reviewing the upload route, we asked ourselves what would happen with very large files. We learned that by the time our route runs, FastAPI has already received the entire upload and stored it in a temporary file, so our code cannot prevent a large file from being sent. What we can control however is how much of it we load into memory: we read at most limit + 1 bytes (5 MB + 1). If that extra byte exists, the file is over the limit and we reject it without loading the rest into memory.
- We learned the Content-Type header proves nothing, so we added Pillow to open the uploaded bytes, confirm the real format matches the claimed one, and call verify() to reject corrupt files. Pillow’s documentation is where we learned about DecompressionBombError, which we now catch and reject (1af520c). We wrote tests that send non-image bytes labelled as PNG, a file over 5 MB, and a real PNG generated in memory, to confirm each case behaves correctly. 
- During the code review, we found out we were creating a new storage client for every request. Creating a boto3 client is expensive and one client can be shared, so we cached a single instance and injected it with FastAPI’s Depends (a86dae8). This taught us something about testing too: the cached client survives between tests, so the test fixtures clear the cache, and the tests replace boto3.client with a stub so CI never contacts R2.

# What we still need to learn
- Uploaded photos keep their original metadata, which can include GPS coordinates, so we plan to re-encode images to strip it. 
- Upload and delete write to R2 and the database in separate steps, so a failure between them can leave a stored file with no profile pointing to it, or a profile pointing to a deleted file. 
- Project media will be larger and more frequent, so we want to learn presigned URLs, which let the browser upload directly to R2 instead of sending files through our API.
