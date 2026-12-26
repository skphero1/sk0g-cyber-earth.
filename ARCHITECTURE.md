# Architecture

The HTML in dist contains the interface and styles. esbuild bundles src/game.js and its dependencies into dist/game.js. Three.js renders the globe, camera descent, instanced tower lights and city. The renderer adjusts resolution as frame times change.

The guided campaign in route.js tracks the active city and a map of building states. Switching keeps the current check, results and local exercise instance for each building. Advancing releases those instances. Only completed rescues and completed steps count toward the recap.

worlds.js builds the desert and winter scenery. captain.js and escort.js animate characters and the harbor patrol. radio.js manages captions and optional browser speech. lab.js manages the practice panel. checks.js uses synthetic fixtures, including an in-memory SQLite exercise through sql.js. The simplified checks are educational demonstrations.
