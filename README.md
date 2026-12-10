[Русский](./README.ru.md)

# web_gen_arucomap

Web implementation of the `genmap.py` tool from the **[Clover](https://github.com/CopterExpress/clover)** firmware (CopterExpress).

Allows you to quickly generate an ArUco marker map (`map.txt`) for the marker-based navigation system in ROS (Clover / aruco_pose) **directly in the browser** — without installing ROS, Python, or any additional packages.

### Demo
[crutoboy.ru/tools/genmap/](https://crutoboy.ru/tools/genmap/)

### Screenshots

<details>
<summary>Click to expand</summary>

![screenshot 1](./images/preview1.webp)
![screenshot 2](./images/preview2.webp)
![screenshot 3](./images/preview3.webp)
![screenshot 4](./images/preview4.webp)

</details>

### Features

- Generation of `map.txt` with parameters fully compatible with the original `genmap.py`
- Real-time map preview
- Dark theme
- Internationalization
- Export of the marker map in vector (SVG) or raster (PNG) format

### Usage in Clover

Copy the generated `map.txt` to the folder:

```bash
~/catkin_ws/src/clover/aruco_pose/map/map.txt
```

And specify it in `aruco.launch` (see the [Clover documentation](https://klever-doc.tech/ROS1/ru/auto_setup.html) for more details).

### Installation and Running (for development)

```bash
git clone https://github.com/crutoboy/web_gen_arucomap.git
cd web_gen_arucomap
npm install
npm run dev
```

For building:

```bash
npm run build
```

The built files will be placed in the `dist/` folder.

### WASM Plugin (map preview)

Map visualization is implemented via a WebAssembly module from a separate repository:

**[web_gen_arucomap_wasm_plugin](https://github.com/crutoboy/web_gen_arucomap_wasm_plugin)**

The module is written in C++ (OpenCV + ArUco) and compiled to WASM.  
The compiled files (`main.js` + `main.wasm`) are located in the folder:

```
public/wasm/
```

The main application loads them and uses them to render the real-time map preview.

> If you want to update the WASM module — build it in the plugin repository and replace the files in `public/wasm/`.

### Technologies

- **Frontend**: HTML + JavaScript (Vite) + Bootstrap 5
- **Map visualization**: WebAssembly (C++ / OpenCV / ArUco)
- No backend

### License

[MIT](LICENSE) (same as the original Clover).

---

**Author:** [crutoboy](https://github.com/crutoboy)  
**Mirror:** https://git.crutoboy.ru/crutoboy/web_gen_arucomap  
**Original project:** [CopterExpress/clover](https://github.com/CopterExpress/clover)
