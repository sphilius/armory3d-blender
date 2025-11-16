# CLAUDE.md - AI Assistant Guide for Armory3D

**Last Updated**: 2025-11-16
**Repository**: armory3d-blender
**Version**: 2025.9.0
**Target Blender**: 4.5+ LTS

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Repository Structure](#repository-structure)
3. [Key Technologies](#key-technologies)
4. [Development Workflow](#development-workflow)
5. [Important Files and Modules](#important-files-and-modules)
6. [Common Tasks](#common-tasks)
7. [Testing and Quality](#testing-and-quality)
8. [Current State and Roadmap](#current-state-and-roadmap)
9. [Contributing Guidelines](#contributing-guidelines)
10. [Troubleshooting](#troubleshooting)

---

## Project Overview

### What is Armory3D?

Armory3D is an open-source 3D game engine integrated as a Blender add-on, providing a complete game development pipeline from asset creation to multi-platform deployment.

**Core Value Propositions:**
- **Unified Workflow**: Develop games entirely within Blender
- **Cross-Platform**: Single codebase → Windows, macOS, Linux, HTML5, mobile
- **Dual Programming Paradigms**: Visual logic nodes (527 types) + Haxe scripting
- **Modern Rendering**: PBR materials, deferred/forward rendering, global illumination
- **Lightweight**: ~20MB runtime footprint

### License

zlib/libpng License (permissive, commercial-friendly)

### Key Links

- **Website**: https://armory3d.org/
- **Manual**: https://github.com/armory3d/armory/wiki
- **API Docs**: https://api.armory3d.org/
- **Community**: https://armory3d.org/engine/community
- **Issues**: https://github.com/armory3d/armory/issues

---

## Repository Structure

```
armory3d-blender/
├── armory.py                      # Main Blender add-on entry point (938 lines)
│
├── armory/                        # Blender integration layer
│   ├── blender/
│   │   ├── arm/                   # Python modules (35 files, ~18,694 lines)
│   │   │   ├── exporter.py        # Scene export (3,549 lines)
│   │   │   ├── make.py            # Build orchestration (1,058 lines)
│   │   │   ├── props.py           # Blender UI properties (634 lines)
│   │   │   ├── utils.py           # Utilities (1,210 lines)
│   │   │   ├── write_data.py      # Scene serialization (872 lines)
│   │   │   ├── nodes_logic.py     # Logic node definitions
│   │   │   └── ...                # 28+ other modules
│   │   └── data/
│   │       ├── arm_data.blend     # Template Blender file
│   │       └── skydome.blend      # Sky template
│   │
│   ├── Sources/                   # Haxe engine source (~65,264 lines)
│   │   ├── armory/
│   │   │   ├── data/              # Configuration data
│   │   │   ├── logicnode/         # 527 visual logic nodes
│   │   │   ├── math/              # Vector/matrix utilities
│   │   │   ├── object/            # Game objects and transforms
│   │   │   ├── renderpath/        # Rendering pipelines
│   │   │   ├── system/            # Core systems (FSM, events, input)
│   │   │   ├── trait/             # Game traits/components
│   │   │   ├── network/           # Networking (WebSocket, HTTP)
│   │   │   └── ui/                # Canvas UI system
│   │   └── iron/                  # 3D graphics framework (56 files)
│   │
│   ├── Shaders/                   # 54+ rendering passes
│   │   ├── bloom_pass/            # Post-processing effects
│   │   ├── deferred_light/        # Deferred rendering
│   │   ├── ssao/                  # Screen-space ambient occlusion
│   │   ├── ssr_pass/              # Screen-space reflections
│   │   └── ...                    # 50+ other shader passes
│   │
│   └── Assets/                    # Engine assets
│       ├── hosek/                 # Sky model data
│       └── ies/                   # IES light profiles
│
├── lib/                           # External libraries
│   ├── armory2d/                  # 2D sprite framework
│   ├── armory_tools/              # Build tools (UglifyJS, CMFT)
│   ├── haxebullet/                # Bullet physics bindings
│   └── haxerecast/                # Navigation/pathfinding
│
├── Kha/                           # Game framework (integrated submodule)
├── Krom/                          # Runtime binaries (~20 MB per platform)
├── nodejs/                        # Node.js for build process
├── armorcore/                     # Core runtime C++ wrapper
│
├── api/                           # API documentation generation
│   └── README.md                  # Haxe → dox → HTML pipeline
│
├── .github/
│   ├── workflows/
│   │   └── krom.yml               # CI/CD pipeline (needs update)
│   └── ISSUE_TEMPLATE/            # Bug report and feature request templates
│
├── README.md                      # Main project overview
├── changes.md                     # Breaking changes history
├── LICENSE.md                     # zlib/libpng license
├── checkstyle.json                # Haxe code quality rules
└── .editorconfig                  # Editor configuration
```

### Size Breakdown

| Component | Size | Lines of Code |
|-----------|------|---------------|
| **Total Repository** | 301 MB | ~84,000+ |
| Python (Blender layer) | ~3.2 MB | ~18,694 |
| Haxe (Engine core) | ~2.2 MB | ~65,264 |
| Krom runtime | ~20 MB | N/A (binary) |
| Shaders | ~1 MB | ~5,000+ (GLSL) |

---

## Key Technologies

### Languages

- **Python 3.x**: Blender add-on, build orchestration, asset export
- **Haxe 4.x**: Game engine core, cross-platform compilation
- **GLSL**: Shader programming (330+ shader version)
- **JavaScript**: Build tools (Node.js, UglifyJS)

### Frameworks and Libraries

| Library | Purpose | Location |
|---------|---------|----------|
| **Kha** | Game development framework | Integrated in repo |
| **Kinc** | Low-level graphics/IO abstraction | Via Kha |
| **Iron** | 3D engine framework | `armory/Sources/iron/` |
| **Bullet3D** | Physics simulation | `lib/haxebullet/` |
| **Recast** | AI navigation and pathfinding | `lib/haxerecast/` |
| **Krom** | Runtime environment | `Krom/` binaries |
| **Blender Python API** | Scene access and UI | System-provided |

### Build System

1. **Blender Layer** (Python)
   - Scene export: `.blend` → JSON scene data
   - Material translation: Shader nodes → Armory materials
   - Build orchestration: Triggers Haxe compilation

2. **Engine Compilation** (Haxe + Kha)
   - Haxe source → Platform-specific code
   - Kha build system: `nodejs Kha/make.js [target]`
   - Shader compilation: GLSL → Platform shaders

3. **Runtime** (Krom)
   - Executes compiled Haxe code
   - Loads assets and shaders
   - Platform-specific rendering

---

## Development Workflow

### Setting Up Development Environment

1. **Clone Repository**
   ```bash
   git clone https://github.com/armory3d/armory.git
   cd armory
   ```

2. **Install in Blender**
   - Open Blender → Edit → Preferences → Add-ons
   - Install from `armory.py`
   - Enable "Armory" add-on

3. **Development Tools**
   - **IDE**: VSCode with Haxe extension
   - **Python IDE**: PyCharm or VSCode with Python extension
   - **Shader Editor**: Any GLSL-compatible editor

### Code Style

**Python** (`.editorconfig` + PEP 8):
- Indentation: 4 spaces
- Max line length: 120 characters
- Naming: `snake_case` for functions/variables

**Haxe** (`checkstyle.json`):
- Indentation: Tabs (4-space equivalent)
- Naming: `camelCase` for variables, `PascalCase` for classes
- Braces: Required for all control structures
- Strings: Double quotes, use interpolation

### Git Workflow

**Branching Strategy**:
- `main`: Stable releases
- Feature branches: `feature/description` or `username/description`
- AI branches: `claude/description-sessionid`

**Commit Messages**:
- Format: `Action description` (e.g., "Fix texture coordinate for Blender 4.5")
- Keep commits focused and atomic
- Reference issues: "Fixes #123" or "Closes #456"

---

## Important Files and Modules

### Python Layer (Blender Integration)

| File | Lines | Purpose |
|------|-------|---------|
| `armory.py` | 938 | Add-on registration, preferences, Blender integration |
| `arm/exporter.py` | 3,549 | **CRITICAL**: Converts Blender scenes to Armory format |
| `arm/make.py` | 1,058 | **CRITICAL**: Build orchestration and compilation |
| `arm/props.py` | 634 | Blender UI properties and panels |
| `arm/utils.py` | 1,210 | Utility functions used throughout |
| `arm/write_data.py` | 872 | Scene data serialization to JSON |
| `arm/write_probes.py` | 485 | Probe rendering and lightmap baking |
| `arm/nodes_logic.py` | ~2,000 | Logic node definitions and code generation |
| `arm/make_logic.py` | ~800 | Logic node → Haxe code generator |
| `arm/make_renderpath.py` | ~600 | Render path configuration |
| `arm/assets.py` | ~500 | Asset management and caching |

**Key Entry Points**:
- Scene export: `exporter.py::export_scene()`
- Build trigger: `make.py::play()` or `make.py::build()`
- Property registration: `props.py::register()`

### Haxe Layer (Engine Core)

**Critical Subsystems**:

1. **Trait System** (`armory/trait/`)
   - Component-based game object scripting
   - Key traits:
     - `FirstPersonController.hx`: FPS camera and movement
     - `ThirdPersonController.hx`: Third-person camera
     - `OverheadPersonController.hx`: Top-down camera (new!)
     - `PhysicsDrag.hx`: Physics interaction
     - `NavAgent.hx`: AI navigation

2. **Logic Node System** (`armory/logicnode/`)
   - 527 visual programming nodes
   - Categories: Math, Logic, Events, Physics, Animation, Values
   - Each node: `NodeName.hx` (runtime) + Python definition (Blender)

3. **Rendering Pipeline** (`armory/renderpath/`)
   - `RenderPathDeferred.hx`: Deferred rendering
   - `RenderPathForward.hx`: Forward rendering
   - `RenderPathRaytraced.hx`: Experimental raytracing

4. **Physics** (`armory/trait/physics/`)
   - Bullet3D wrapper
   - Rigid bodies, soft bodies, constraints
   - Raycasting and collision detection

5. **Networking** (`armory/network/`)
   - WebSocket client/server
   - HTTP requests
   - Multiplayer framework

**Iron Framework** (`iron/`):
- Lower-level 3D framework
- Scene graph, data structures, resource management
- Platform abstraction layer

### Shader System

**Shader Organization** (`armory/Shaders/`):

Each shader pass is a directory containing:
- `{name}.frag.glsl`: Fragment shader
- `{name}.vert.glsl`: Vertex shader
- `{name}.json`: Shader metadata and parameters

**Key Shader Passes**:
- `deferred_light/`: Main lighting pass
- `ssao/`: Screen-space ambient occlusion
- `ssr_pass/`: Screen-space reflections
- `bloom_pass/`: Bloom post-processing
- `taa_pass/`: Temporal anti-aliasing
- `volumetric_light/`: God rays and fog

---

## Common Tasks

### Adding a New Logic Node

1. **Create Haxe Runtime** (`armory/Sources/armory/logicnode/`)
   ```haxe
   package armory.logicnode;

   class MyNewNode extends LogicNode {
       public function new(tree: LogicTree) {
           super(tree);
       }

       override function run(from: Int) {
           // Node logic here
           runOutput(0);
       }
   }
   ```

2. **Register in Python** (`armory/blender/arm/nodes_logic.py`)
   ```python
   def add_node_MyNew(nodes, parent):
       nodes.add_node('ArmLogicTreeNodeType', MyNewNode.name)
       # Configure inputs/outputs
   ```

3. **Add to Category** (same file)
   ```python
   category['My Category'].append(('MyNew', 'My New Node'))
   ```

4. **Test**: Open Blender → Logic Node Editor → Verify node appears

### Modifying the Exporter

**Location**: `armory/blender/arm/exporter.py`

**Common Modifications**:
- Adding new object types: `export_object()` function
- Material export: `export_material()` function
- Custom properties: `export_properties()` function

**Testing**:
1. Modify `exporter.py`
2. Restart Blender (or disable/enable add-on)
3. Export a test scene
4. Check exported JSON in `build_directory/compiled/Assets/`

### Creating a Custom Trait

1. **Create Haxe File** (`armory/Sources/armory/trait/`)
   ```haxe
   package armory.trait;

   class MyCustomTrait extends armory.Trait {
       public function new() {
           super();
           notifyOnInit(init);
           notifyOnUpdate(update);
       }

       function init() {
           // Initialization code
       }

       function update() {
           // Per-frame update
       }
   }
   ```

2. **Register in Blender**:
   - Add trait to object in Armory properties panel
   - Or attach via logic nodes

3. **Build and Test**:
   - Click "Play" in Blender
   - Trait runs on assigned objects

### Adding a Shader Pass

1. **Create Directory** (`armory/Shaders/my_pass/`)

2. **Vertex Shader** (`my_pass.vert.glsl`)
   ```glsl
   #version 330
   in vec3 pos;
   uniform mat4 MVP;

   void main() {
       gl_Position = MVP * vec4(pos, 1.0);
   }
   ```

3. **Fragment Shader** (`my_pass.frag.glsl`)
   ```glsl
   #version 330
   out vec4 fragColor;

   void main() {
       fragColor = vec4(1.0, 0.0, 0.0, 1.0);
   }
   ```

4. **Metadata** (`my_pass.json`)
   ```json
   {
       "shader_type": "pass",
       "contexts": [
           {
               "name": "my_pass",
               "vertex_shader": "my_pass.vert.glsl",
               "fragment_shader": "my_pass.frag.glsl"
           }
       ]
   }
   ```

5. **Integrate in Render Path** (`armory/Sources/armory/renderpath/`)
   - Add pass to render path sequence
   - Configure inputs/outputs

---

## Testing and Quality

### Code Quality Tools

**Haxe**: `checkstyle.json`
- Run: `haxelib run checkstyle -s armory/Sources/`
- Checks: Naming conventions, spacing, unused code

**Python**: Manual review (no automated linting currently)
- Follow PEP 8 guidelines
- Use type hints where possible

### Testing Strategy

**Current State**:
- No automated unit tests
- Manual testing via example projects
- Community testing through issue reports

**Recommended Testing**:
1. **Before Committing**:
   - Test with simple scene (cube + light + camera)
   - Export to target platform
   - Verify build completes without errors
   - Run exported game

2. **Platform Testing**:
   - Windows: Test regularly
   - Linux: Test for major changes
   - macOS: Test for major changes
   - HTML5: Test web export

3. **Blender Version Testing**:
   - Ensure compatibility with Blender 4.5, 4.2, 3.6, 3.3

### CI/CD Pipeline

**Current** (`.github/workflows/krom.yml`):
- Runs on every push
- Compiles Krom runtime
- **Status**: Outdated (still uses external repos)

**Needs Improvement**:
- Update to use integrated submodules
- Add shader compilation tests
- Add logic node generation tests
- Platform-specific builds

---

## Current State and Roadmap

### Recent Accomplishments (2024-2025)

✅ **Dependency Consolidation** (Dec 2024)
- All submodules integrated into main repo
- Simplified installation process

✅ **Blender 4.5 Support** (Oct-Nov 2025)
- Texture coordinate fixes
- Material node compatibility

✅ **New Character Controllers** (Sep 2025)
- `OverheadPersonController` for top-down games
- Enhanced `FirstPersonController`

✅ **Physics Improvements** (Oct 2025)
- Rigid body groups and masks
- Better collision handling

✅ **Particle System Fixes** (Sep 2025)
- Distribution improvements
- Rotation-based emission

### Known Issues

⚠️ **High Priority**:
1. CI/CD pipeline outdated (uses old repo structure)
2. Documentation gaps for new features
3. Raytracing implementation incomplete

⚠️ **Medium Priority**:
4. Mobile platform support needs maturation
5. Build error messages not beginner-friendly
6. No automated testing framework

⚠️ **Low Priority**:
7. API documentation lacks tutorials
8. macOS/Linux receive less testing than Windows

### Roadmap (Inferred)

**Q4 2025 - Q1 2026**:

1. **Documentation** (High Priority)
   - Complete API documentation with examples
   - Migration guides for Blender versions
   - Video tutorials for common tasks

2. **CI/CD Modernization** (High Priority)
   - Update GitHub Actions workflow
   - Add automated testing
   - Platform-specific build verification

3. **Blender 4.5+ Full Support** (High Priority)
   - Continued compatibility testing
   - Support new Blender features
   - Performance optimization

4. **Character Controller Ecosystem** (Medium Priority)
   - Third-person controller variants
   - Vehicle controller
   - Flying/swimming controllers

5. **Raytracing Completion** (Medium Priority)
   - Finish raytraced render path
   - Hardware requirements documentation
   - Fallback options for older GPUs

6. **Example Projects** (Medium Priority)
   - Beginner tutorial game
   - Showcase projects demonstrating features
   - Template projects for common genres

---

## Contributing Guidelines

### Before Contributing

1. **Check Existing Issues**:
   - https://github.com/armory3d/armory/issues
   - Avoid duplicate work

2. **Discuss Major Changes**:
   - Open an issue first for significant features
   - Get feedback from maintainers

3. **Follow Code Style**:
   - Python: PEP 8, 4 spaces
   - Haxe: `checkstyle.json` rules, tabs

### Pull Request Process

1. **Fork and Branch**:
   ```bash
   git checkout -b feature/my-feature
   ```

2. **Make Changes**:
   - Keep commits focused
   - Write clear commit messages
   - Test thoroughly

3. **Submit PR**:
   - Describe what changed and why
   - Reference related issues
   - Include testing steps

4. **Code Review**:
   - Address feedback promptly
   - Update based on maintainer comments

5. **Merge**:
   - Maintainers will merge when approved
   - Delete branch after merge

### Active Contributors

- **moisesjpelaez**: Core maintainer, general fixes, physics, rendering
- **ObiNoWanKenobi**: Character controllers, documentation
- **Community**: Bug reports, feature requests, testing

---

## Troubleshooting

### Build Errors

**"Haxe compilation failed"**:
- Check Haxe is installed: `haxe --version`
- Verify Haxe libraries: `haxelib list`
- Check build log in Blender console

**"Shader compilation failed"**:
- Verify GLSL syntax in shader files
- Check shader version compatibility (330+)
- Review shader metadata JSON

**"Cannot find module 'arm'"**:
- Restart Blender to reload add-on
- Verify add-on is enabled in preferences
- Check Python console for import errors

### Export Issues

**"Scene export failed"**:
- Check Blender console for Python errors
- Verify all objects have valid data
- Simplify scene to isolate problem

**"Assets not loading in game"**:
- Check `build_directory/compiled/Assets/`
- Verify asset paths in exported JSON
- Check file permissions

### Runtime Errors

**"Krom crashes on startup"**:
- Check Haxe compilation completed successfully
- Verify platform-specific Krom binary exists
- Review Krom console output

**"Logic nodes not working"**:
- Verify logic node tree is attached to object
- Check node connections in Blender
- Review generated Haxe code in build directory

### Platform-Specific Issues

**Windows**:
- Ensure Visual Studio redistributables installed
- Check antivirus isn't blocking Krom.exe

**macOS**:
- Allow Krom.app in System Preferences → Security
- Check Xcode command-line tools installed

**Linux**:
- Verify OpenGL drivers installed
- Check library dependencies: `ldd Krom`

---

## Additional Resources

### Documentation

- **Manual**: https://github.com/armory3d/armory/wiki
- **API Reference**: https://api.armory3d.org/
- **Haxe API**: https://api.haxe.org/
- **Kha Framework**: https://github.com/Kode/Kha/wiki

### Community

- **Forum**: https://armory3d.org/engine/community
- **Discord**: Available via community page
- **GitHub Issues**: https://github.com/armory3d/armory/issues

### Learning Resources

- **Tutorial Series**: Check community forum for latest
- **Example Projects**: https://github.com/armory3d/armory_examples
- **Shader Programming**: GLSL tutorials at learnopengl.com

---

## Quick Reference

### File Locations

| What | Where |
|------|-------|
| Add-on entry point | `armory.py` |
| Scene exporter | `armory/blender/arm/exporter.py` |
| Build system | `armory/blender/arm/make.py` |
| Logic nodes (Haxe) | `armory/Sources/armory/logicnode/` |
| Logic nodes (Python) | `armory/blender/arm/nodes_logic.py` |
| Traits | `armory/Sources/armory/trait/` |
| Shaders | `armory/Shaders/` |
| Render paths | `armory/Sources/armory/renderpath/` |
| Physics | `lib/haxebullet/` |
| Navigation | `lib/haxerecast/` |

### Command Reference

```bash
# Build Krom runtime
cd armory_ci
nodejs/node-linux64 Kha/make.js krom --shaderversion 330

# Generate API docs
cd api
haxe docs.hxml

# Run Haxe checkstyle
haxelib run checkstyle -s armory/Sources/
```

### Version Support

| Software | Versions |
|----------|----------|
| Blender | 4.5, 4.2, 3.6, 3.3 (LTS) |
| Haxe | 4.x |
| Python | 3.x (Blender's Python) |
| GLSL | 330+ |
| OpenGL | 3.3+ |

---

## Contact and Support

**Bugs**: https://github.com/armory3d/armory/issues
**Features**: https://github.com/armory3d/armory/issues
**Community**: https://armory3d.org/engine/community
**Security**: Email maintainers (see GitHub profile)

---

**This document is maintained by AI assistants and the Armory3D community.**
**Last updated**: 2025-11-16 by Claude (Anthropic AI Assistant)
