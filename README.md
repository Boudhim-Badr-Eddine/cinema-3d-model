# Cinema 3D Model

A stadium-seating cinema auditorium in a single file, [`cinema.glb`](cinema.glb) (about 630 KB).

- 412 red velvet seats in 14 rows, with armrests
- Curved widescreen, curtains, acoustic wall panels, ceiling and LED details

## Technologies used

| Technology | Role |
|---|---|
| **Blender** | Modelling the room, seat and armrest |
| **Blender glTF 2.0 exporter** (5.3.43) | Export to GLB |
| **glTF 2.0 / GLB** | 3D file format with PBR materials |
| **Node.js + glTF-Transform** | Assembling the parts into one file and placing the seats |
| **EXT_mesh_gpu_instancing** | Draws the repeated seats and armrests efficiently |
| **KHR material extensions** | Velvet sheen, clearcoat, glowing lights, unlit screen |
| **glTF Validator** | Checking the file (0 errors, 0 warnings) |
| **Three.js** | Test rendering in the browser |

## Use it

Load it with Three.js:

```js
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';

new GLTFLoader().load('cinema.glb', gltf => scene.add(gltf.scene));
```

The file contains no lamps, so add your own lights to the scene.
