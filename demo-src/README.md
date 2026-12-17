# Live demo builds

`public/demo/` holds static builds of the four projects, so each one runs on
webwired.site without a backend. Each patch here, applied to that project's repo,
adds a `src/demo/` folder that answers the app's `/api` calls in the browser:

| Project | Demo backend |
|---|---|
| ai-knowledge-assistant | Sample handbook documents, BM25 keyword retrieval, extractive answers with `[n]` citations, streamed like SSE |
| analytics-dashboard | A year of orders from the project's own seed script (`analytics-dashboard-data.json`), every endpoint re-implemented in JS. Also registers Chart.js `LineController`, which the production build needs |
| realtime-task-manager | Auth, projects, members and tasks stored in localStorage; Socket.io swapped for a BroadcastChannel stand-in so open tabs sync live; HashRouter for static hosting |
| unified-file-manager | No backend needed; header links point to sibling builds |

## Rebuilding a demo
```bash
git clone https://github.com/Abhishek1074/<project> && cd <project>
git apply ../webwired-site/demo-src/<project>.patch
# analytics only: cp ../webwired-site/demo-src/analytics-dashboard-data.json client/src/demo/data.json
cd client && npm install
npx vite build --base=./ --outDir ../../webwired-site/public/demo/<project> --emptyOutDir
# realtime-task-manager: add --config vite.demo.config.js
```
The "Live demo" badge is added to each built `index.html` after the build.
