# Project Stellar: Solar System

Project Stellar is an interactive 3D model of the Solar System written in C++. Every pixel on screen is drawn by graphics algorithms we implemented ourselves, from line drawing and polygon filling up to curves, perspective projection and shading. No graphics library or game engine is used.

You can fly the camera around the Sun, speed time up to watch the planets orbit, and click any planet to read about it.

![The Stellar application showing the Sun, the eight planets, the Moon and a comet](screenshots/app_overview.png)

## Contents

1. [What the application does](#1-what-the-application-does)
2. [Quick start](#2-quick-start)
3. [Controls](#3-controls)
4. [How it is drawn](#4-how-it-is-drawn)
5. [Algorithm outputs](#5-algorithm-outputs)
6. [Testing](#6-testing)
7. [Project structure](#7-project-structure)
8. [Technologies and tools](#8-technologies-and-tools)
9. [Group members and responsibilities](#9-group-members-and-responsibilities)
10. [Known limitations](#10-known-limitations)

## 1. What the application does

### Explore the Solar System in 3D

The Sun, all eight planets, Earth's Moon and a comet move along their orbits in real time. Drag with the mouse to look around, scroll to zoom in, and use W, A, S and D to move. The small map in the top-right corner always shows where everything is from above.

| Looking down from above | Close to Earth and the Moon |
|---|---|
| ![Top-down view of the orbits](screenshots/app_top_down.png) | ![Close-up of the shaded, textured planets with Earth and the Moon](screenshots/app_earth_moon_closeup.png) |

### Click a planet to learn about it

Clicking a planet (or pressing a number key) selects it. The camera glides over to centre on it, a marker spins around it, and a panel opens with its size, distance from the Sun, length of year and day, number of moons and one interesting fact.

| Saturn selected | Jupiter selected |
|---|---|
| ![Saturn's facts panel](screenshots/app_saturn_selected.png) | ![Jupiter's facts panel](screenshots/app_jupiter_selected.png) |

### Watch time pass

- **Orbits:** each planet takes its real relative time to go around the Sun, so Mercury laps the Sun four times for every Earth year.
- **Spin:** planets turn on their axes. Venus and Uranus spin backwards, as they do in reality.
- **Speed:** time can run from a quarter of a day to a whole year every second, or be paused.
- **The Moon** orbits Earth while Earth orbits the Sun.
- **A comet** loops around the Sun on a smooth curved path, trailing a fading tail.

### Take the guided tour

Press **F** and the camera flies itself through a series of viewpoints: low past the planets, then high above the Sun, and back. Any mouse or keyboard input hands control back to you.

![A frame from the guided camera tour](screenshots/app_guided_tour.png)

### Lighting and surfaces

Each planet is shaded as a sphere lit by the Sun, so the side facing away from the Sun is darker. Surfaces are generated, not loaded from image files: Jupiter and Saturn have cloud bands and Jupiter has its Great Red Spot, Earth has oceans, continents and ice caps, Mars has dark patches and polar caps, and Mercury and the Moon are cratered.

## 2. Quick start

You need a C++17 compiler, CMake 3.20 or newer, and Git. [docs/RUNNING.md](docs/RUNNING.md) explains how to install them step by step on Windows, macOS and Linux.

**1. Download the project**

```bash
git clone https://github.com/WTavasi/3D-Solar-Navigator.git
cd 3D-Solar-Navigator
```

**2. Build it**

On Windows (PowerShell, with MSYS2 MinGW installed):

```powershell
cmake -S . -B build -G "MinGW Makefiles"
cmake --build build
```

On macOS or Linux:

```bash
cmake -S . -B build
cmake --build build
```

**3. Run it**

On Windows, this opens the interactive window:

```powershell
.\build\stellar.exe
```

On macOS or Linux the window is not available, so the application saves a picture instead:

```bash
./build/stellar --snapshot --day 120 --select Saturn --out saturn.bmp
```

| Snapshot option | What it does |
|---|---|
| `--day N` | Shows the Solar System N days after the start |
| `--select NAME` | Centres on Sun, Mercury to Neptune, or Moon and opens its facts panel |
| `--out FILE.bmp` | Where to save the picture |
| `--size WIDTHxHEIGHT` | The picture's size, for example `1920x1080` |

Snapshot mode also works on Windows: `.\build\stellar.exe --snapshot`.

## 3. Controls

| Control | Action |
|---|---|
| Drag with the left mouse button | Rotate the view |
| Mouse wheel | Zoom in and out |
| W, A, S, D | Move the view |
| Click a body | Select it and show its facts |
| 0 | Select the Sun |
| 1 to 8 | Select Mercury to Neptune |
| 9 | Select the Moon |
| Esc | Clear the selection and return to the Sun |
| + and - | Speed time up or slow it down |
| Space | Pause or resume |
| F | Start or stop the guided tour |
| R | Reset the view |

## 4. How it is drawn

The application draws each frame onto our own `RasterCanvas`, a grid of pixels. On Windows that grid is copied to the window about 60 times a second. Each frame is built in layers: the starfield, the orbits, the asteroid belt, then the planets from the farthest to the nearest (the painter's algorithm), so near planets correctly cover far ones. The facts panel, map and text are drawn last.

This table shows where each technique from the course appears in the application.

| Technique | Where it is used |
|---|---|
| Bresenham line drawing | Orbits, Saturn's rings and panel borders |
| DDA line drawing | The comet's fading tail |
| Midpoint circle | The Sun's glow, the selection ring, planet dots on the map |
| Midpoint ellipse | The orbits on the top-view map |
| Scan-line polygon filling | Every planet, the facts panel and the map background |
| Sutherland-Hodgman clipping | Keeps the facts panel on screen near the edges |
| Polygon transformations (translate, rotate, scale) | The spinning, pulsing marker around the selected planet |
| Cubic Bézier curve | The comet's orbit |
| Catmull-Rom spline | The camera's path during the guided tour |
| Orbit mathematics | Planet and Moon positions and axial spin over time |
| 3D camera and perspective projection | Turning 3D positions into screen pixels as you rotate, zoom and pan |
| Lambert shading | The light and dark sides of each planet |
| Procedural texture mapping | Bands, continents, ice caps and craters, turning with each planet's spin |
| Bitmap font | All on-screen text, drawn pixel by pixel |

## 5. Algorithm outputs

Each algorithm also has its own demonstration. These images are produced by the visual tests and saved in `output/`.

| | | |
|---|---|---|
| **DDA line drawing**<br>![DDA](screenshots/algorithms/dda.png) | **Bresenham line drawing**<br>![Bresenham](screenshots/algorithms/bresenham.png) | **Polygon transformations**<br>![Polygon operations](screenshots/algorithms/polygon_operations.png) |
| **Sutherland-Hodgman clipping**<br>![Polygon clipping](screenshots/algorithms/polygon_clipping.png) | **Scan-line filling**<br>![Polygon filling](screenshots/algorithms/polygon_filling.png) | **Midpoint circle**<br>![Midpoint circle](screenshots/algorithms/midpoint_circle.png) |
| **Midpoint ellipse**<br>![Midpoint ellipse](screenshots/algorithms/midpoint_ellipse.png) | **Cubic Bézier curve**<br>![Bezier curve](screenshots/algorithms/bezier_curve.png) | **Catmull-Rom spline**<br>![Catmull-Rom spline](screenshots/algorithms/catmull_rom_spline.png) |
| **2D Solar System scene**<br>![2D scene](screenshots/algorithms/solar_system_2d.png) | **Camera projection from three angles**<br>![Camera projection](screenshots/algorithms/camera_projection.png) | **120 days of orbital motion**<br>![Orbit motion](screenshots/algorithms/orbit_motion.png) |

To run a single demonstration, build the project and run its program, for example `./build/bresenham_line_drawing` (add `.exe` on Windows). The others are `digital_differential_analyzer`, `polygon_representation_and_operations`, `polygon_clipping`, `polygon_filling`, `midpoint_circle_drawing`, `midpoint_ellipse_drawing`, `bezier_curve` and `catmull_rom_spline`. On Windows, `camera_interactive_demo` is a separate demonstration of the camera controls.

## 6. Testing

The project has 163 automated test cases plus 14 image tests, run as 32 test programs at three levels:

- **Unit tests** check each algorithm against worked examples from the course textbook and against rules that must always hold, for example that every pixel of a line is within half a pixel of the true line.
- **Integration tests** check that the pieces work together: the scene over a full Neptune year, the camera, and the whole application driven by simulated clicks and key presses.
- **Visual tests** save the images shown in section 5 as evidence.

Run them all after building:

```bash
ctest --test-dir build --output-on-failure
```

A successful run ends with `100% tests passed, 0 tests failed out of 32`. The tests also run automatically on GitHub for every pull request. See [docs/TESTING.md](docs/TESTING.md) for the full test report, including the defects the tests found and how they were fixed.

## 7. Project structure

```text
3D-Solar-Navigator/
├── include/
│   ├── raster/raster_canvas.h       The pixel canvas and BMP saving
│   ├── algorithms/                  One header per algorithm
│   │   ├── lines/                   DDA, Bresenham
│   │   ├── polygons/                Transformations, clipping, filling
│   │   ├── shapes/                  Midpoint circle and ellipse
│   │   ├── curves/                  Bézier, Catmull-Rom
│   │   └── orbit/                   Orbit mathematics
│   ├── scene/                       2D Solar System scene and the 3D camera
│   └── app/                         The Stellar application, facts and font
├── src/
│   ├── main.cpp                     Starts the application
│   ├── app/                         The application's simulation and drawing
│   ├── camera/                      Camera, and the camera demo
│   └── algorithms/                  One demonstration program per algorithm
├── tests/                           Unit, integration and visual tests
├── output/                          Images saved by the visual tests
├── screenshots/                     Images used in this README
├── docs/
│   ├── RUNNING.md                   Full setup and run guide
│   └── TESTING.md                   Testing guide and test report
├── .github/workflows/               Builds and tests every pull request
└── CMakeLists.txt                   Build configuration
```

Each algorithm is written once, in a header under `include/algorithms/`. The demonstration programs, the tests and the application all use that same header, so the tests check exactly the code the application runs.

## 8. Technologies and tools

- **C++17:** the whole project, with only the standard library.
- **Win32 API:** opens the window on Windows and receives mouse and keyboard input. It is only used to show the finished pixels; all drawing is our own.
- **CMake and CTest:** build the project and run the tests on any system.
- **GCC, Clang and MinGW:** the compilers the project is built and tested with.
- **Git and GitHub:** version control, pull requests, and GitHub Actions for automatic testing.
- **Visual Studio Code:** code editing.

## 9. Group members and responsibilities

| Group member | Registration number | Responsibility |
|---|---|---|
| Rabadiya Vinit Manishkumar | 149227 | Core rendering and orbit mathematics |
| Wafula Mornylyne Mutilah | 164534 | Core rendering and orbit mathematics support |
| Odhiambo Eugene Onyango | 166333 | Camera and navigation controls |
| Patel Radha Saileshkumar | 149226 | Scene design, colours, object sizes, and lighting |
| Tavasi Wyclef Wasike | 166082 | **Testing and integration**<br>• Built the test framework and the automated test suite (163 test cases at unit, integration and visual level) and made GitHub run it on every pull request<br>• Moved each algorithm into one shared header so the demos, tests and application all use the same code<br>• Found and fixed defects in the ellipse, polygon filling and raster canvas code<br>• Integrated the algorithms, orbit mathematics and camera into the interactive Stellar application: the Windows window, snapshot mode, planet selection and facts panel, the Moon, axial spin, the comet, the guided tour, shading and surface textures<br>• Wrote the testing guide and test report ([docs/TESTING.md](docs/TESTING.md)) and the setup and run guide ([docs/RUNNING.md](docs/RUNNING.md)) |
| Wanjiku Esther Jesicah | 166232 | Documentation, repository management, and presentation |

## 10. Known limitations

- **The interactive window is Windows only.** On macOS and Linux the application saves still images instead.
- **Not to scale.** Planet sizes and distances are scaled so everything fits on screen together. Orbit times, spin directions and the order and relative size of the planets are realistic.
- **Simplified orbits.** Orbits are centred on the Sun, whereas real orbits have the Sun slightly off-centre.
- **Software drawing.** Every pixel is computed on the CPU, so a very large or maximised window can lower the frame rate on slower computers.
- **Similar colours.** Venus and Jupiter are close shades of orange, and Earth and Neptune close shades of blue.
- **The camera demo keeps its own planet list,** separate from the main application.
