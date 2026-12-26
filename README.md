# SK0G Cyber Earth

Fly from orbit into New York Harbor, Dubai and Kyiv. Captain SK0G guides players through 20 fictional security scenarios in each city. All 180 checks run locally. The game never tests live systems.

## Play

Open dist/index.html in a WebGL2 browser, or serve dist with `python3 -m http.server 8000 --directory dist`. Open http://localhost:8000/ for the local server. No account or API key is required.

Choose Start game. Click a tower or press A–T to select it. Repeat its letter or use the action button to perform a step. You can switch buildings without losing progress. Escape pauses play, ? asks for help, + adds monsters and 0 requests a restart. Next stage lets you leave early. A restart or reload clears the run.

## Rebuild

With Node.js and npm installed, run `npm ci` and `npm run build`. Serve the entire dist directory including sql-asm.js and both license notices. Browser speech availability depends on the device.

See [Architecture](ARCHITECTURE.md) and [development prompts](PROMPTS.md). Geography uses Natural Earth via world-atlas. Third-party notices are in dist.
