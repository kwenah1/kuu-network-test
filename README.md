# Kuu network test

A two-minute test of how quickly a phone reaches the cloud regions the Kuu project might use (Phase 0 spike S5). Open the page, choose where you are and how you are connected, and press **Start the test**. It uses less than 1 MB of data and sends nothing anywhere until you choose to share the result code.

The page is a single file, [index.html](index.html), with no server code. It contacts only AWS regional health-check endpoints and Cloudflare's speed-test site.
