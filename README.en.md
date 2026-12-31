![RumiCar logo](https://www.rumicar.com/wp-content/uploads/2020/08/IMG_0184.png "RumiCar logo")
![RumiCar photo](https://www.rumicar.com/wp-content/uploads/2020/05/rumicar_logo.jpg "RumiCar photo")

# RumiCar

**English** | [日本語](README.md)

> [!IMPORTANT]
> ## 📢 Announcement
>
> **The RumiCar Arduino library has been published to the Arduino Library Manager.**
>
> Installation steps (all done inside Arduino IDE):
>
> 1. Open **Sketch → Include Library → Manage Libraries...** in Arduino IDE
> 2. Type `RumiCar` in the search box
> 3. Click **Install** on the `RumiCar` entry
> 4. When prompted to install the dependency (VL53L0X), choose **Install all**
>
> Library source code (for reference): [RumiCar-group/RumiCar-lib](https://github.com/RumiCar-group/RumiCar-lib)
>
> The local copy that used to be under `ArduinoAndESP32/Libraries/` **has been removed**. Older materials may still say "select RumiCar.zip" — that procedure no longer works; please use the Library Manager above.

RumiCar is a platform to develop autonomous driving algorithms with a palm-sized vehicle. The program and the programming language depend on the computer module (CM) you use: for Arduino Nano and ESP32, use the [ArduinoAndESP32](https://github.com/RumiCar-group/RumiCar/tree/master/ArduinoAndESP32) folder; for Raspberry Pi Zero W, use the [RasPi](https://github.com/RumiCar-group/RumiCar/tree/master/RasPi) folder (the RasPi version is written in Python); for Raspberry Pi Zero 2 W with a camera, use the separate [RumiCar-Zero2Cam](https://github.com/RumiCar-group/RumiCar-Zero2Cam) repository (write the SD-card image, no build needed — see the [Zero2Cam](Zero2Cam/README.en.md) folder for a short guide).

The images below link to YouTube videos — click to watch:

- [Introduction of RumiCar](https://youtu.be/DxaY2eCzJzo)
- [RumiCar collision avoidance](https://youtu.be/95pc_4Wf14U)
- [RumiCar on the test course](https://youtu.be/oHujTh9AwAw)
- [Onboard camera view](https://youtu.be/16kOgLMo-Tg)

[![Introduction of RumiCar](http://img.youtube.com/vi/DxaY2eCzJzo/0.jpg)](https://www.youtube.com/watch?v=DxaY2eCzJzo "Introduction of RumiCar")
[![RumiCar collision avoidance](http://img.youtube.com/vi/95pc_4Wf14U/0.jpg)](https://youtu.be/95pc_4Wf14U "RumiCar collision avoidance")
[![RumiCar test drive](http://img.youtube.com/vi/oHujTh9AwAw/0.jpg)](https://www.youtube.com/watch?v=oHujTh9AwAw "RumiCar test drive")
[![Onboard camera view](http://img.youtube.com/vi/16kOgLMo-Tg/0.jpg)](https://www.youtube.com/watch?v=16kOgLMo-Tg "Onboard camera view")

### Related repositories (the RumiCar family)

<!-- AUTO-REPOS-EN:START -->
<!-- この表は自動生成です。手で編集しないでください(毎日、公開リポジトリ一覧から再生成されます)。
     説明文・表示順の変更は .github リポジトリの profile/repos-meta.json を編集してください。
     This table is auto-generated daily from the org's public repositories.
     Edit profile/repos-meta.json in the .github repository to change descriptions/order. -->
| Repository | Description | ★ |
|---|---|---|
| [**RumiCar**](https://github.com/RumiCar-group/RumiCar) | Main repository: sample programs, hands-on textbooks (PDF), wiring diagrams, build docs, simulator programs and courses | 35 |
| [**RumiCar-Simulator**](https://github.com/RumiCar-group/RumiCar-Simulator) | Browser-based autonomous-driving simulator (no install, real-car compatible) | - |
| [**RumiCar-PhotoStrip**](https://github.com/RumiCar-group/RumiCar-PhotoStrip) | Bandwidth-friendly photo strip for any website (generic web component, MIT) | - |
| [**RumiCar-VideoLoop**](https://github.com/RumiCar-group/RumiCar-VideoLoop) | Video digest window: silent teasers in random rotation, click through to the full video (MIT) | - |
| [**RumiCarRos**](https://github.com/RumiCar-group/RumiCarRos) | ROS 2 support for RumiCar | 3 |
| [**RumiCar-Zero2Cam**](https://github.com/RumiCar-group/RumiCar-Zero2Cam) | RumiCar on Raspberry Pi Zero 2 W with camera: onboard C++ driving program, C# PC driving manager, and the standard SD card image (from Releases) | 1 |
| [**RumiCar-lib**](https://github.com/RumiCar-group/RumiCar-lib) | Source of the Arduino library (install via the Arduino IDE Library Manager - no need to download from here) | - |
| [**RumiCar-eLearning**](https://github.com/RumiCar-group/RumiCar-eLearning) | RumiCar e-Learning へのコメント・改良案の受付窓口。Issues からどうぞ。 / Comments and ideas for the RumiCar e-Learning lessons - please open an issue. | - |
| [**RumiCar-AutoPost-Guide**](https://github.com/RumiCar-group/RumiCar-AutoPost-Guide) | Publish a WordPress post; What's New and the Facebook Page update automatically. A bilingual methods guide (ja/en) — setup, pitfalls, and log-based verification. | - |
| [**RumiCar-ReleaseNotes-Guide**](https://github.com/RumiCar-group/RumiCar-ReleaseNotes-Guide) | Publish a GitHub Release, get paired JA/EN WordPress articles automatically — a methods guide with the reference implementation from rumicar.com | - |
| [**RumiCarEX**](https://github.com/RumiCar-group/RumiCarEX) | Fork of a related project (derived vehicle) | - |
| [**micro-airc**](https://github.com/RumiCar-group/micro-airc) | Fork of a related project (AI RC car) | 1 |
| [**rumicar-duck**](https://github.com/RumiCar-group/rumicar-duck) | Fork of a related project (duck-style car) | - |
<!-- AUTO-REPOS-EN:END -->

### Folder guide

- [**ArduinoAndESP32**](https://github.com/RumiCar-group/RumiCar/tree/master/ArduinoAndESP32)<br>Sample programs for the Arduino Nano and ESP32 versions of the RumiCar computer module (CM). The hands-on exercises themselves (Exercise, Exercise-1.1 … 4.2) ship as examples of the RumiCar library (v0.6.0 or later; Exercise-4, improving a sketch together with an AI coding agent, ships from v0.5.0 with an `AGENTS.md` and answer sketches; Exercise-2.5 and 3.3 and the steering strength — the second argument of `RC_steer` — from v0.6.0): open them from **File → Examples → RumiCar** in Arduino IDE. This folder keeps the advanced exercises (Exercise-A2.3 etc.) and other samples. The hands-on textbook lives in the [ハンズオン用テキスト (hands-on text)](https://github.com/RumiCar-group/RumiCar/tree/master/Hands-on%20text) folder — start there.

  - **Exercise 1 — Let's measure distance!**<br>RumiCar carries three laser ranging (ToF) modules at the front of the vehicle. They shine a human-safe laser at an object and measure distance from the ***time*** it takes the reflection to come back. Sound travels at over 1,000 km/h, but light is about ***880,000 times*** faster — measuring that tiny interval to get a distance is remarkable.
    - **Exercise 1.1 — Measure with the centre sensor**<br>Use the centre one of the three ranging modules and display the measured distance in real time on your PC with the Arduino IDE Serial Monitor. Move your hand back and forth in front of the sensor and watch the value change.
    - **Exercise 1.2 — All three sensors at once**<br>Run the left, centre, and right sensors simultaneously and display all three distances in real time.
    - **Exercise 1.3 — Try the Serial Plotter**<br>The Arduino IDE can also plot data as a live graph. Using the same program as Exercise 1.2, the three distances are drawn as colour-coded curves. Wave your hand in front of the sensors and work out which colour belongs to which sensor. (No dedicated program — reuse Exercise 1.2.)
  - **Exercise 2 — Motor control**<br>RumiCar uses motors for steering and for driving. Let the CM move them under program control.
    - **Exercise 2.1 — Turn the steering**<br>Swing the front wheels left and right, holding each side for 0.5 seconds, forever.
    - **Exercise 2.2 — Speed control**<br>Drive the rear wheels and change their rotation speed step by step. Listen to the motor pitch change as you watch the wheels.
    - **Exercise 2.3 — Forward and reverse**<br>Drive RumiCar forwards and backwards. If you have no space to run it, hold the car firmly and watch the rear wheels change direction.
    - **Exercise 2.4 — Zig-zag driving**<br>Drive forward while steering left and right. Again, holding the car in your hand works fine for checking the behaviour.
    - **Exercise 2.5 — Change the steering strength**<br>`RC_steer` takes an optional second value, the steering strength (0–255). Steer left and right at strength 255 (the strongest) and 128 (half) and compare how the front wheels move. The steering is a DC motor, not a servo, so how far the wheels turn for a given strength depends on the car and the battery: use the strength as a guide such as "30 % more" or "half".
  - **Exercise 3 — Autonomous driving basics**<br>Make decisions from the sensor readings: measure the distance to obstacles ahead and walls on both sides, stop, and steer while driving.
    - **Exercise 3.1 — A car that stops safely**<br>The car stops when it sees an obstacle ahead, resumes when the obstacle is gone, and backs away if the obstacle keeps approaching. Use your hand as the obstacle: does RumiCar stop without hitting it? Does it retreat when your hand closes in?
    - **Exercise 3.2 — Driving through town**<br>Set up a real course and let RumiCar drive it, watching the walls on both sides and obstacles ahead.
    - **Exercise 3.3 — A car that drives smoothly**<br>The Exercise 3.2 car always steers left or right, so it weaves. Go straight when the left and right distances are close, steer towards the wider side when they are not, and adjust the steering strength while driving (1.3 times when it is not enough, half when the car swings past the middle). Watch the strength (Power) change in the Serial Monitor.
- [**ESP32**](https://github.com/RumiCar-group/RumiCar/tree/master/ESP32)<br>The ESP32 CM has built-in Wi-Fi and Bluetooth. Sample programs here read the distance sensors wirelessly and control RumiCar over the air.
  - **BLE**<br>Bluetooth Low Energy communication with a smartphone (iPhone + the BLE Scanner app displays the three distance readings). Multi-connect is supported, so several phones can connect to one RumiCar at the same time — great for letting visitors connect with their own phones at exhibitions.
  - **Bluetooth**<br>Bluetooth serial (Exercise 1.2 for the ESP32 CM): pair RumiCar with a Windows PC, read distances without a cable, and send single-letter commands to drive it like an RC car. The sample understands `r`, `l`, `f`, `b` (right, left, forward, back — lower case, 0.5 s each), sent from the Serial Monitor.
    - Pairing with Windows 10: Settings → Devices → Bluetooth & other devices → Add Bluetooth or other device → Bluetooth → select **RumiCar_ESP32**; then check Device Manager → Ports (COM & LPT) for "Standard Serial over Bluetooth link (COM #)" (two entries appear), and set Tools → Serial Port in the Arduino IDE to that COM port.
- [**RasPi**](https://github.com/RumiCar-group/RumiCar/tree/master/RasPi)<br>The Python library (RumiCar.py) and sample programs for the Raspberry Pi Zero W version of the CM. The function names, the meaning of the values and the return values are the same as in the Arduino library (RumiCar-lib v0.7.0, including the steering strength and RC_setReadLimit, which sets the limit of RC_read), and the exercise line-up mirrors the Arduino one: Exercise 1 (1.1–1.2), Exercise 2 (2.1–2.5), Exercise 3 (3.1–3.3). Programs are written with `setup()` and `loop()` as on Arduino and run as `python3 ../RumiCar.py Exercise-1.1.py`.
- [**Zero2Cam**](https://github.com/RumiCar-group/RumiCar/tree/master/Zero2Cam)<br>Signpost for the RumiCar with a Raspberry Pi Zero 2 W and a Camera Module 2. The software lives in the separate [**RumiCar-Zero2Cam**](https://github.com/RumiCar-group/RumiCar-Zero2Cam) repository (C++ on the car, a C# driving-manager app on the PC); write the SD-card image from its [Releases](https://github.com/RumiCar-group/RumiCar-Zero2Cam/releases) and the software is ready (no build needed). The PC shows the status and the camera image, records them, and pushes improved decision data back to the car. The wiring is the same as the Raspberry Pi Zero W CM.
- [**ハンズオン用テキスト (hands-on text)**](https://github.com/RumiCar-group/RumiCar/tree/master/Hands-on%20text)<br><!-- handson-text:begin -->The hands-on textbook (text version 3.4, Japanese and English PDFs, 202 pages each): RumiCar's history and mechanics, how to run the sample programs, Exercise-2.5 and 3.3 with the steering strength, and Exercise-4 (improving a sketch together with an AI, including asking it by voice with /voice and the rationale for the numbers). Each PDF is about 14 MB; GitHub may fail to preview it, so download it first.<!-- handson-text:end -->
- [**教育機関向け追加課題 (extra exercises for schools)**](https://github.com/RumiCar-group/RumiCar/tree/master/%E6%95%99%E8%82%B2%E6%A9%9F%E9%96%A2%E5%90%91%E3%81%91%E8%BF%BD%E5%8A%A0%E8%AA%B2%E9%A1%8C)<br>Additional assignments for classes and seminars that use RumiCar as teaching material — research-project seeds and group-work tasks that push students to think deeper and build better algorithms.
- [**開発用資料 (build documentation)**](https://github.com/RumiCar-group/RumiCar/tree/master/%E9%96%8B%E7%99%BA%E7%94%A8%E8%B3%87%E6%96%99)<br>Documentation for building your own RumiCar vehicle or CM (in Japanese; the build guide is also available in English).
  1. To build your own RumiCar, start with [How to Build a RumiCar](%E9%96%8B%E7%99%BA%E7%94%A8%E8%B3%87%E6%96%99/How%20to%20Build%20a%20RumiCar.pdf) (English, text version 1.7; Japanese original: [RumiCarの作り方](%E9%96%8B%E7%99%BA%E7%94%A8%E8%B3%87%E6%96%99/RumiCar%E3%81%AE%E4%BD%9C%E3%82%8A%E6%96%B9.pdf)), then verify your build with "RumiCarの動作確認方法" (How to verify a RumiCar, Japanese). We would love to see your original RumiCars!
  2. Received a RumiCar, or worried about shipping damage? Follow the same verification guide.
  3. Per-CM pin assignment tables are provided — follow them when wiring a home-built CM so the programs stay compatible.
  - **Wiring diagrams**: Arduino Nano (the standard starting point), Raspberry Pi Zero W (for Python / image recognition / AI), ESP32 (for Wi-Fi, Bluetooth, neural networks), the vehicle-side wiring table, and a combined pin-assignment sheet covering Arduino Nano / ESP32 / RasPi / Obniz.

- **RumiCar Simulator (browser-based)**<br>Write and test RumiCar driving programs in your browser → [**RumiCar Simulator**](https://www.rumicar.com/simulator/). No hardware needed; experience the handling differences between drivetrains (FF/FR/4WD × normal/drift). Arduino C++ programs written in the simulator **run unmodified on the real RumiCar**. Source code: [**RumiCar-group/RumiCar-Simulator**](https://github.com/RumiCar-group/RumiCar-Simulator) (self-hosting instructions included).
  - [**programs**](https://github.com/RumiCar-group/RumiCar/tree/master/programs)<br>Driving programs for the simulator: six "Fable Racing Line" programs tuned per drivetrain, with their **design rationale, the meaning of every constant, and real-car tuning steps** explained in [programs/README.md](https://github.com/RumiCar-group/RumiCar/tree/master/programs) (each .ino also documents why it is set up the way it is). Modified programs can be contributed to [programs/community](https://github.com/RumiCar-group/RumiCar/tree/master/programs/community) by pull request and become reusable by everyone from the simulator's "🌐 Community" list.
  - [**courses**](https://github.com/RumiCar-group/RumiCar/tree/master/courses)<br>Course data for the simulator: 30 test courses plus user-contributed courses ([courses/community](https://github.com/RumiCar-group/RumiCar/tree/master/courses/community)). See [courses/README.md](https://github.com/RumiCar-group/RumiCar/tree/master/courses) for how to contribute.

### Hardware overview

The vehicle carries **three laser time-of-flight (ToF) distance sensors** (left, centre, right) at the front. A computer module (CM) reads them and drives the steering and drive motors. The CM connects to your PC over USB for programming.

Several CMs are supported, depending on what you want to do:

| CM | Language | Typical use |
|---|---|---|
| **Arduino Nano** | C++ | The standard starting point |
| **ESP32** | C++ | Wi-Fi / Bluetooth / BLE, neural networks (advanced) |
| **Raspberry Pi Zero W** | Python | Image recognition and AI (advanced) |
| **Raspberry Pi Zero 2 W + camera** | C++ (car) / C# (PC) | Autonomous driving with the camera image streamed to and recorded on the PC, where the decision data is improved. Distributed as an SD-card image → [RumiCar-Zero2Cam](https://github.com/RumiCar-group/RumiCar-Zero2Cam) (same wiring as the Zero W CM) |
| **Obniz** | — | Covered in the pin-assignment sheet |

Wiring diagrams, the pin-assignment sheet, and the build/verification guides are in the [build documentation folder](https://github.com/RumiCar-group/RumiCar/tree/master/%E9%96%8B%E7%99%BA%E7%94%A8%E8%B3%87%E6%96%99) described above. If you build your own CM, follow the pin-assignment sheet so programs stay compatible.

### Get involved

RumiCar is built by volunteers, and we are looking for people and companies to join us:

- Software (autonomous-driving algorithms, IDE, image recognition, Autoware)
- Hardware (vehicle development and production, CM development, PCB design)
- Website editing and administration (WordPress), technical mentoring
- Outreach (YouTube video editing, event announcements), event organising, fundraising

Send your areas of interest and motivation to **info@RumiCar.com**. We are also planning development, classes, training, and conferences in other countries, and are looking for local partners.

### Other important links

- [**RumiCar website**](https://www.rumicar.com)<br>We want to keep growing the website — if you would like to help edit it, please get in touch!
- [**RumiCar YouTube**](https://www.youtube.com/channel/UCVg3CBSVBcc_00FdC6q2wDg)<br>Introduction videos, driving footage, and development-test videos. Subscriptions welcome — and so are video editors!
- [**RumiCar group (Facebook)**](https://www.facebook.com/groups/rumicar)<br>Join us!
- [**connpass**](https://rumicar.connpass.com)<br>Announcements and sign-ups for driving meetups, development classes, and online seminars (Japan).
- [**Recorded hands-on stream**](https://youtu.be/99zH73B8NUo)<br>An archived RumiCar event in collaboration with ALGYAN, with exercise walk-throughs and demos.

Issues and pull requests are welcome **in English or Japanese**.

---

*Original English translation assistance: Emi Ito. Updated 2026-10-20 to match the current Japanese README.*
