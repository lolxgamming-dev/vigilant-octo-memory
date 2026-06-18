<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>3D Interactive Website</title>
  <style>
    html, body {
      margin: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: #050816;
      font-family: Arial, sans-serif;
    }
    canvas { display: block; }
    .ui {
      position: absolute;
      top: 16px;
      left: 16px;
      z-index: 10;
      color: white;
      background: rgba(0,0,0,0.4);
      padding: 12px 14px;
      border-radius: 12px;
      max-width: 320px;
      backdrop-filter: blur(8px);
    }
    .ui h1 { margin: 0 0 8px; font-size: 18px; }
    .ui p { margin: 6px 0; font-size: 13px; line-height: 1.4; }
    .btn {
      margin-top: 10px;
      padding: 10px 14px;
      border: 0;
      border-radius: 10px;
      background: #6c63ff;
      color: #fff;
      font-weight: 700;
      cursor: pointer;
    }
    .fallback {
      display: none;
      position: absolute;
      inset: 0;
      background: #111827;
      color: white;
      padding: 24px;
      box-sizing: border-box;
    }
    .fallback code {
      display: block;
      background: #0b1220;
      padding: 12px;
      border-radius: 10px;
      margin-top: 12px;
      overflow-x: auto;
    }
  </style>
</head>
<body>
  <div class="ui">
    <h1>Interactive 3D Scene</h1>
    <p>Drag to rotate. Scroll to zoom.</p>
    <p>Click the center cube to change color.</p>
    <button class="btn" id="randomize">Randomize</button>
  </div>

  <div class="fallback" id="fallback">
    <h1>Your browser needs a newer setup</h1>
    <p>This page works best in Chrome, Edge, Firefox, or Safari with a local web server.</p>
    <p>Run it like this:</p>
    <code>python -m http.server 8000</code>
    <p>Then open:</p>
    <code>http://localhost:8000</code>
  </div>

  <script type="importmap">
    {
      "imports": {
        "three": "https://cdn.jsdelivr.net/npm/three@0.184.0/build/three.module.js",
        "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.184.0/examples/jsm/"
      }
    }
  </script>

  <script type="module">
    import * as THREE from 'three';
    import { OrbitControls } from 'three/addons/controls/OrbitControls.js';

    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x050816);

    const camera = new THREE.PerspectiveCamera(60, innerWidth / innerHeight, 0.1, 1000);
    camera.position.set(0, 2.5, 6);

    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(innerWidth, innerHeight);
    renderer.setPixelRatio(Math.min(devicePixelRatio, 2));
    document.body.appendChild(renderer.domElement);

    const controls = new OrbitControls(camera, renderer.domElement);
    controls.enableDamping = true;

    const ambient = new THREE.AmbientLight(0xffffff, 1.2);
    scene.add(ambient);

    const light = new THREE.PointLight(0x6c63ff, 2, 100);
    light.position.set(4, 5, 4);
    scene.add(light);

    const floor = new THREE.Mesh(
      new THREE.PlaneGeometry(30, 30),
      new THREE.MeshStandardMaterial({ color: 0x111827, roughness: 1 })
    );
    floor.rotation.x = -Math.PI / 2;
    floor.position.y = -1.5;
    scene.add(floor);

    const mainCube = new THREE.Mesh(
      new THREE.BoxGeometry(1.3, 1.3, 1.3),
      new THREE.MeshStandardMaterial({ color: 0xffffff, roughness: 0.25, metalness: 0.6 })
    );
    scene.add(mainCube);

    const shapes = [];
    const geometries = [
      new THREE.SphereGeometry(0.6, 32, 32),
      new THREE.TorusGeometry(0.55, 0.2, 16, 100),
      new THREE.ConeGeometry(0.7, 1.3, 32),
      new THREE.OctahedronGeometry(0.7)
    ];

    const colors = [0xff6b6b, 0x4dabf7, 0x51cf66, 0xffd43b, 0x845ef7];

    for (let i = 0; i < 10; i++) {
      const mesh = new THREE.Mesh(
        geometries[i % geometries.length],
        new THREE.MeshStandardMaterial({
          color: colors[i % colors.length],
          roughness: 0.4,
          metalness: 0.35
        })
      );
      mesh.position.set((Math.random() - 0.5) * 9, Math.random() * 2 + 0.2, (Math.random() - 0.5) * 9);
      mesh.userData.spin = {
        x: (Math.random() - 0.5) * 0.02,
        y: (Math.random() - 0.5) * 0.02,
        z: (Math.random() - 0.5) * 0.02
      };
      scene.add(mesh);
      shapes.push(mesh);
    }

    const raycaster = new THREE.Raycaster();
    const mouse = new THREE.Vector2();

    function randomColor() {
      return Math.floor(Math.random() * 0xffffff);
    }

    function onClick(e) {
      mouse.x = (e.clientX / innerWidth) * 2 - 1;
      mouse.y = -(e.clientY / innerHeight) * 2 + 1;

      raycaster.setFromCamera(mouse, camera);
      const hits = raycaster.intersectObject(mainCube);
      if (hits.length) {
        mainCube.material.color.setHex(randomColor());
        mainCube.scale.setScalar(1.15);
        setTimeout(() => mainCube.scale.setScalar(1), 120);
      }
    }

    addEventListener('click', onClick);

    document.getElementById('randomize').addEventListener('click', () => {
      scene.background = new THREE.Color(randomColor());
      light.color.setHex(randomColor());
      mainCube.material.color.setHex(randomColor());
      shapes.forEach(s => s.material.color.setHex(randomColor()));
    });

    function animate() {
      requestAnimationFrame(animate);

      mainCube.rotation.x += 0.01;
      mainCube.rotation.y += 0.013;

      shapes.forEach(s => {
        s.rotation.x += s.userData.spin.x;
        s.rotation.y += s.userData.spin.y;
        s.rotation.z += s.userData.spin.z;
      });

      light.position.x = Math.sin(performance.now() * 0.001) * 4;
      light.position.z = Math.cos(performance.now() * 0.001) * 4;

      controls.update();
      renderer.render(scene, camera);
    }

    animate();

    addEventListener('resize', () => {
      camera.aspect = innerWidth / innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(innerWidth, innerHeight);
      renderer.setPixelRatio(Math.min(devicePixelRatio, 2));
    });
  </script>

  <script>
    if (!window.WebGLRenderingContext) {
      document.getElementById('fallback').style.display = 'block';
    }
  </script>
</body>
</html>

