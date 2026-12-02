# Algorithm Visualizer

Explore BFS, DFS, Dijkstra and A* with editable obstacles, start/goal cells, animations and path statistics.

## Run locally

```sh
python -m http.server 8000
```

Open http://localhost:8000.

## Deployment

In Settings → Pages select Deploy from a branch, main, / (root). Confirm the deployment succeeds before sharing the URL.

## Limitations

Unit-cost four-directional grid; DFS does not guarantee a shortest path. Weighted terrain is not supported.

## Automated tests

Run `node --test engine.test.js` with Node.js 22. The search engine is independent of the UI; tests cover valid routes, shortest paths, unreachable goals and invalid endpoints. GitHub Actions runs these tests on pushes and pull requests.

## Manual smoke check

Compare BFS and A* path lengths; build a complete barrier and check the no-path result.

## License

[MIT](LICENSE).
