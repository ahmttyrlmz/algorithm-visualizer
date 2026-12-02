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

## Manual smoke check

Compare BFS and A* path lengths; build a complete barrier and check the no-path result.

## License

[MIT](LICENSE).
