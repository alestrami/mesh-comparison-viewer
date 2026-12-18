# mesh-comparison-viewer

A simple web page to compare 3D representations side by side, in a grid: meshes, point clouds and 3D Gaussian Splatting. Each cell has its own camera (drag to rotate, scroll to zoom).

The example shows a daruma doll: its mesh, a point cloud sampled from it, a 4,000-triangle version and the 3D Gaussian Splatting reconstruction.

## Use it with your own files

Put the files next to `index.html` and list them in `GRID_CONFIG`, one array per row:

```js
const GRID_CONFIG = [
  [
    { type: 'model-viewer', path: 'assets/object.glb',  label: 'Mesh' },
    { type: 'three-pc',     path: 'assets/points.glb',  label: 'Point cloud' },
    { type: 'three-obj',    path: 'assets/object.obj',  label: 'Mesh with wireframe' },
    { type: 'three-splat',  path: 'assets/object.splat', label: '3D Gaussian Splatting' }
  ]
];
```

| type | file | shown as |
|---|---|---|
| `model-viewer` | `.glb` | with its own materials, through [model-viewer](https://modelviewer.dev/) |
| `three-pc` | `.glb` with points | points coloured by height |
| `three-obj` | `.obj` | flat shaded, with the wireframe on top |
| `three-splat` | `.splat` | 3D Gaussian Splatting, through [GaussianSplats3D](https://github.com/mkkellogg/GaussianSplats3D) |

Then serve the folder, for example with `python3 -m http.server`, and open the page. Opening `index.html` directly from disk does not work, because the browser blocks loading the files.

Built with [three.js](https://threejs.org/).
