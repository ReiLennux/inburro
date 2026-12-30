# Carga temporal: System.IO.FileSystem.Watcher 4.3.0

- Fecha: 2026-12-29
- Paquete: System.IO.FileSystem.Watcher
- Versión: 4.3.0
- Target framework solicitado: net6.0
- Grupo activo del paquete: .NETStandard1.3
- Estado: carga temporal solicitada por el usuario; sin remediación CVE.

## Motivo

Carga temporal en el repositorio local para resolver el paquete offline. Se incluye el cierre transitivo completo para net6.0, que consume el grupo `.NETStandard1.3` de System.IO.FileSystem.Watcher 4.3.0.

El grupo `.NETFramework4.6` del paquete no declara dependencias de paquete; usa ensamblados del framework (`mscorlib`, `System`).

## Validación

- 22 `.nupkg` descargados en `dependabot/packages/System.IO.FileSystem.Watcher/4.3.0/`.
- Los 22 pasaron `unzip -t`.
- Los 22 `.nuspec` coinciden en id y versión con el archivo.
- Cierre verificado contra los `.nuspec` descargados: 16 dependencias directas y 0 faltantes o con versión inferior.
- Manifiesto: `dependabot/manifests/System.IO.FileSystem.Watcher.json`.

## Árbol de dependencias para net6.0

```text
System.IO.FileSystem.Watcher 4.3.0 (net6.0; grupo .NETStandard1.3)
├─ Microsoft.NETCore.Platforms 1.1.0
├─ Microsoft.Win32.Primitives 4.3.0
│  ├─ Microsoft.NETCore.Platforms 1.1.0 (repetido)
│  ├─ Microsoft.NETCore.Targets 1.1.0
│  └─ System.Runtime 4.3.0
│     ├─ Microsoft.NETCore.Platforms 1.1.0 (repetido)
│     └─ Microsoft.NETCore.Targets 1.1.0 (repetido)
├─ runtime.native.System 4.3.0
│  ├─ Microsoft.NETCore.Platforms 1.1.0 (repetido)
│  └─ Microsoft.NETCore.Targets 1.1.0 (repetido)
├─ System.Collections 4.3.0
│  ├─ Microsoft.NETCore.Platforms 1.1.0 (repetido)
│  ├─ Microsoft.NETCore.Targets 1.1.0 (repetido)
│  └─ System.Runtime 4.3.0 (repetido)
├─ System.IO.FileSystem 4.3.0
│  ├─ Microsoft.NETCore.Platforms 1.1.0 (repetido)
│  ├─ Microsoft.NETCore.Targets 1.1.0 (repetido)
│  ├─ System.IO 4.3.0
│  │  ├─ Microsoft.NETCore.Platforms 1.1.0 (repetido)
│  │  ├─ Microsoft.NETCore.Targets 1.1.0 (repetido)
│  │  ├─ System.Runtime 4.3.0 (repetido)
│  │  ├─ System.Text.Encoding 4.3.0
│  │  │  ├─ Microsoft.NETCore.Platforms 1.1.0 (repetido)
│  │  │  ├─ Microsoft.NETCore.Targets 1.1.0 (repetido)
│  │  │  └─ System.Runtime 4.3.0 (repetido)
│  │  └─ System.Threading.Tasks 4.3.0
│  │     ├─ Microsoft.NETCore.Platforms 1.1.0 (repetido)
│  │     ├─ Microsoft.NETCore.Targets 1.1.0 (repetido)
│  │     └─ System.Runtime 4.3.0 (repetido)
│  ├─ System.IO.FileSystem.Primitives 4.3.0
│  │  └─ System.Runtime 4.3.0 (repetido)
│  ├─ System.Runtime 4.3.0 (repetido)
│  ├─ System.Runtime.Handles 4.3.0
│  │  ├─ Microsoft.NETCore.Platforms 1.1.0 (repetido)
│  │  ├─ Microsoft.NETCore.Targets 1.1.0 (repetido)
│  │  └─ System.Runtime 4.3.0 (repetido)
│  ├─ System.Text.Encoding 4.3.0 (repetido)
│  └─ System.Threading.Tasks 4.3.0 (repetido)
├─ System.IO.FileSystem.Primitives 4.3.0 (repetido)
├─ System.Resources.ResourceManager 4.3.0
│  ├─ Microsoft.NETCore.Platforms 1.1.0 (repetido)
│  ├─ Microsoft.NETCore.Targets 1.1.0 (repetido)
│  ├─ System.Globalization 4.3.0
│  │  ├─ Microsoft.NETCore.Platforms 1.1.0 (repetido)
│  │  ├─ Microsoft.NETCore.Targets 1.1.0 (repetido)
│  │  └─ System.Runtime 4.3.0 (repetido)
│  ├─ System.Reflection 4.3.0
│  │  ├─ Microsoft.NETCore.Platforms 1.1.0 (repetido)
│  │  ├─ Microsoft.NETCore.Targets 1.1.0 (repetido)
│  │  ├─ System.IO 4.3.0 (repetido)
│  │  ├─ System.Reflection.Primitives 4.3.0
│  │  │  ├─ Microsoft.NETCore.Platforms 1.1.0 (repetido)
│  │  │  ├─ Microsoft.NETCore.Targets 1.1.0 (repetido)
│  │  │  └─ System.Runtime 4.3.0 (repetido)
│  │  └─ System.Runtime 4.3.0 (repetido)
│  └─ System.Runtime 4.3.0 (repetido)
├─ System.Runtime 4.3.0 (repetido)
├─ System.Runtime.Extensions 4.3.0
│  ├─ Microsoft.NETCore.Platforms 1.1.0 (repetido)
│  ├─ Microsoft.NETCore.Targets 1.1.0 (repetido)
│  └─ System.Runtime 4.3.0 (repetido)
├─ System.Runtime.Handles 4.3.0 (repetido)
├─ System.Runtime.InteropServices 4.3.0
│  ├─ Microsoft.NETCore.Platforms 1.1.0 (repetido)
│  ├─ Microsoft.NETCore.Targets 1.1.0 (repetido)
│  ├─ System.Reflection 4.3.0 (repetido)
│  ├─ System.Reflection.Primitives 4.3.0 (repetido)
│  ├─ System.Runtime 4.3.0 (repetido)
│  └─ System.Runtime.Handles 4.3.0 (repetido)
├─ System.Text.Encoding 4.3.0 (repetido)
├─ System.Threading 4.3.0
│  ├─ System.Runtime 4.3.0 (repetido)
│  └─ System.Threading.Tasks 4.3.0 (repetido)
├─ System.Threading.Overlapped 4.3.0
│  ├─ Microsoft.NETCore.Platforms 1.1.0 (repetido)
│  ├─ System.Resources.ResourceManager 4.3.0 (repetido)
│  ├─ System.Runtime 4.3.0 (repetido)
│  └─ System.Runtime.Handles 4.3.0 (repetido)
├─ System.Threading.Tasks 4.3.0 (repetido)
└─ System.Threading.Thread 4.3.0
   └─ System.Runtime 4.3.0 (repetido)
```

## Paquetes descargados y validados

- Microsoft.NETCore.Platforms 1.1.0 (`Microsoft.NETCore.Platforms.1.1.0.nupkg`, 17960 bytes, SHA-256 `15e338d24b5c39b4099389cc612841eb51ff13c07bb4829f97d39b27420e7023`)
- Microsoft.NETCore.Targets 1.1.0 (`Microsoft.NETCore.Targets.1.1.0.nupkg`, 18162 bytes, SHA-256 `d00a90da0312f22365624ac3f81c6d220edc5cc9ebf71647b4a02e3786e37da4`)
- Microsoft.Win32.Primitives 4.3.0 (`Microsoft.Win32.Primitives.4.3.0.nupkg`, 63333 bytes, SHA-256 `98134398f5cd4d6e785cb9cf014c0146f90839114ceff8f40f42364b240f0c48`)
- runtime.native.System 4.3.0 (`runtime.native.System.4.3.0.nupkg`, 16854 bytes, SHA-256 `64165aa1d9e3bcb5c04d6a575da90581ccba3fe82386c8455e6825acbe710f96`)
- System.Collections 4.3.0 (`System.Collections.4.3.0.nupkg`, 810001 bytes, SHA-256 `69f63b554b43eb0ff9998aab71ef2442bbc321f4b61970c834387bdc88f124a7`)
- System.Globalization 4.3.0 (`System.Globalization.4.3.0.nupkg`, 589136 bytes, SHA-256 `71a2f4a51985484b1aa1e65e58de414d0b46ac0b5a40fc058bc60e64f646e6b2`)
- System.IO 4.3.0 (`System.IO.4.3.0.nupkg`, 703652 bytes, SHA-256 `aeeca74077a414fe703eb0e257284d891217799fc8f4da632b9a54f873c38916`)
- System.IO.FileSystem 4.3.0 (`System.IO.FileSystem.4.3.0.nupkg`, 274316 bytes, SHA-256 `bcd2189ef95acae563d167d17d82a90eb843a6d961a75a4df026269557764d7c`)
- System.IO.FileSystem.Primitives 4.3.0 (`System.IO.FileSystem.Primitives.4.3.0.nupkg`, 94996 bytes, SHA-256 `2cc9df83c5706afb3d70c9eaf67347f085ad02d49f934fc5cb8b3846df6bd648`)
- System.IO.FileSystem.Watcher 4.3.0 (`System.IO.FileSystem.Watcher.4.3.0.nupkg`, 193875 bytes, SHA-256 `a1928dcf6e4721c0c414eb8b5c6e53b3d40987a87f74f074768d06940d9a0fa8`)
- System.Reflection 4.3.0 (`System.Reflection.4.3.0.nupkg`, 700821 bytes, SHA-256 `35049946964bbed3d60e5be6308746c5c56ec949f0f76654468d215ec12c8576`)
- System.Reflection.Primitives 4.3.0 (`System.Reflection.Primitives.4.3.0.nupkg`, 281679 bytes, SHA-256 `e68830581e2f9504e5de38e4d718e7886da8cdb1488d94cbf6e834bac650b813`)
- System.Resources.ResourceManager 4.3.0 (`System.Resources.ResourceManager.4.3.0.nupkg`, 85908 bytes, SHA-256 `89d88e0fddf16dbadbc304a70f898e440f51622fc3fd4e3c79152c9ff5a7586a`)
- System.Runtime 4.3.0 (`System.Runtime.4.3.0.nupkg`, 7263712 bytes, SHA-256 `e75f35dd65e9048b2e03a7d4b44e57691423716750dbf966128909b7deeed118`)
- System.Runtime.Extensions 4.3.0 (`System.Runtime.Extensions.4.3.0.nupkg`, 1060357 bytes, SHA-256 `c0b0c79a8cebf38bf55b6cd8096631c63d0547424360749545a46e0e6d1b77fa`)
- System.Runtime.Handles 4.3.0 (`System.Runtime.Handles.4.3.0.nupkg`, 54854 bytes, SHA-256 `289e5a5e81a9079e98ebe89ea4191da71fc07da243022b71e2fae42ea47b826b`)
- System.Runtime.InteropServices 4.3.0 (`System.Runtime.InteropServices.4.3.0.nupkg`, 2597020 bytes, SHA-256 `f2c0c7f965097c247eedee277e97ed8fffa5b2d122662c56501b9e476ce61e02`)
- System.Text.Encoding 4.3.0 (`System.Text.Encoding.4.3.0.nupkg`, 327281 bytes, SHA-256 `19cb475462d901afebaa404d86c0469ec89674acafe950ee6d8a4692e3a404b8`)
- System.Threading 4.3.0 (`System.Threading.4.3.0.nupkg`, 708088 bytes, SHA-256 `643437751e29cd5c266aa060e2169c65a55e9d0ff7c8017fb95ec15d95e38967`)
- System.Threading.Overlapped 4.3.0 (`System.Threading.Overlapped.4.3.0.nupkg`, 167673 bytes, SHA-256 `b545f4f7d082864a96887c8fff57b88c66336408e022d84c39d32688e18c50d9`)
- System.Threading.Tasks 4.3.0 (`System.Threading.Tasks.4.3.0.nupkg`, 840017 bytes, SHA-256 `679ad77c9d445e9dc6df620a646899ea4a0c8d1bb49fc0b5346af0a5d21e9f8c`)
- System.Threading.Thread 4.3.0 (`System.Threading.Thread.4.3.0.nupkg`, 98902 bytes, SHA-256 `a4cb3a44d142de740e1b3f44a887325a63bc60b6aa6b2faafd075ee61a8f5d78`)
