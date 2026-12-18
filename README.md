
<h1 align="center">Hi there, I am <a href="https://ximdoctor.github.io">Andrew</a>!</h1>


I'm an **ML engineer** working primarily on OCR, Russian handwriting recognition and handwritten math. Also I work with various technologies across multiple domains such as **system-level C/C++**, **game dev** and **mobile apps** with **C#** `Unity` and `Kotlin`.

[web-page][portfolio] | [Try the decoder](#try-to-be-the-decoder) | [OCRs](#ocr-coursework) | [Games](#games-and-systems) | [More projects](#more-projects)

**What if I wrote this README by hand?**

![Illustration of OCR converting my printed username, the handwritten greeting and a sigmoid function into Markdown and LaTeX.](assets/mixed-doc.gif)

*An illustrated example. The handwritten line says “Hi, I'm Andrew!”*

## Mixed-Doc-OCR-App · private now

My main project turns mixed documents into editable text. Think of a printed worksheet with answers handwritten in Russian and equations squeezed into the margins.

The app locates each region, sends it to the right recognizer and puts the results back in reading order. If a formula fails validation, the app keeps it and flags it for review. It exports **Markdown, JSON and plain text**.

Now the source code of this project is **private**.

## Try to be the decoder

> Which Git command is hiding in this sequence? To decode it with greedy CTC, merge consecutive repeats, then remove the blanks (`∅`).
>
> `c c o o m m ∅ m i i t t`

<details>
<summary>Reveal the Git command</summary>

**`commit`**. Merging repeats gives `c o m ∅ m i t`. The blank keeps the two runs of `m` separate. Remove it too early and you get `comit`.

</details>

<details>
<summary>Bonus round: Try it in Russian</summary>

How many question marks survive in `К К т т о о ? ? ∅ ? ? ! !`?

<details>
<summary>Check your answer</summary>

**Two.** The sequence becomes `К т о ? ∅ ? !`, then **Кто??!** (“Who??!”).

</details>

</details>


## OCR coursework

<details>
<summary><strong>Two university projects</strong> · Russian handwriting and handwritten math</summary>

These are two earlier course projects. The repositories are public. I haven't released the models separately.

### [Russian handwriting recognition][hand]

[![Two handwritten versions of the Russian word привет and its transcription.](assets/handwriting.png)][hand]

Both samples say **привет** (“hi”). In this Streamlit app, you can write a word on a canvas or upload a page. For a full page, the app splits the handwriting into words, reads each word with a CRNN and joins the results into text.

This is my first OCR work that has been improved later into `Mixed-Doc-OCR-App` based on Transformer models such as TrOCR, not CRNN.

### [Handwritten math to LaTeX][math]

[![A handwritten fraction with a square root and a subscript alongside its typeset form and LaTeX source.](assets/math.png)][math]

Draw an expression or upload a photo. The app displays the LaTeX source alongside the rendered formula. In the example above, check where the square root ends and whether the subscript belongs to the right symbol before exporting the code.

This is the second work which fine-tuned TrOCR has been used inside of `Mixed-Doc-OCR-App` as an handwritten formula recognition module. In comparision with alternative models for the same task, this one clearly did not take the document structure into account, beeing tuned only to predict the sequence of instructions.

</details>


## Research and teaching

**[Propagate Bench][bench]** · AI safety<br>
If everyone earns points for a correct answer but teaching costs points, who volunteers to share? My colleagues and I study free-riding in games played by LLM agents.

**[Sirius.Leto 2025-2026][mentor]** · Mentoring<br>
I mentored a team that combined facial expressions, eye aspect ratio and head pose to estimate student engagement during educational videos.

**[Interactive circuit lab][circuits]** · Teaching<br>
As a part of training as a Computer Science teacher, I build an LC circuit, change the capacitance and watch the oscillations in the cooperation with LLMs (*vibe-coding you know*). [Open the lab][lab]


## Games and systems

<details>
<summary><strong>AndEngine</strong> – From console characters to textured walls – C++17, OpenGL</summary>

[![A first-person view of a maze in AndEngine's original console renderer](assets/andengine.gif)][engine]

**How far away is the next wall?** In my first renderer, the answer determined the height and shading of a column of console characters. In the OpenGL version, each hit also tells me which part of a wall texture to draw.

Both renderers share the same raycasting code. In DDA mode, each ray advances directly to the next grid boundary. To try the textured version, enter `use gl`, then `use dda`, then `start` in the engine console.

[AndEngine][engine] | [OpenGL demo][renderer] | [Raycasting code][ray] | [Console demo][consoleclip]

</details>

<details>
<summary><strong>Flotilla</strong> – How a naval battle bot chooses its next shot – Kotlin, Jetpack Compose</summary>

[![Strategy diagram showing a checkerboard search, four neighbors after one hit, and two possible endpoints after two adjacent hits.](assets/flotilla.png)][flotilla]

This project is focused on creating a mobile game about naval battles on the Kotlin using only Android Studio and what it has, without game engines. There is local and network storage for different matches. Different difficulties of the game with AI, as well as a multiplayer mode. A separate game server is provided, however its code is private now and it’s on break as well.

[Flotilla][flotilla] | [Medium AI strategy][bot] | [Compose board][board]

</details>

<details>
<summary><strong>Xlib Maze Game</strong> – A maze that changes behind you – C, X11, TCP</summary>

[![Two Xlib clients showing blue players, a red enemy and a green exit in the same changing maze.](assets/maze.gif)][maze]

**Watch the cell the red enemy just left.** A passage becomes a wall, and a wall becomes a passage. The blue players are racing to the green exit, but a route that worked a moment ago can disappear.

The server maintains one maze for up to nine players. Separate POSIX threads handle the enemy and the clients, with mutexes protecting shared state. Each Linux client handles X11 events while a network thread receives updates over TCP. The clip shows two clients in the same match.

A client version for Windows is planned in the form of a separate console version. More details about console games below =)

[Xlib Maze Game][maze] | [Server][server] | [Client][client] | [Full gameplay][mazeclip]

</details>

<details>
<summary><strong>Snake Console Game</strong> – Drawing a game with a text cursor just in the Windows console – C++, WinAPI</summary>

[![Three screenshots from Snake in the Windows console showing a running game, a collision and another round.](assets/snake-console.png)][snakegame]

**A row of green zeros is the snake.** The apple is a red `a`. I use the Windows console API to move the cursor, switch colors and redraw the board every 200 milliseconds.

A `std::deque` stores the body coordinates. Each move adds a head at the front. The tail comes off the back whenever the deque exceeds the current length limit. Eating an apple raises that limit. The score resets between rounds while the session high score survives.

The game even supports music, but to make it work, you’ll need to download a separate .wav file. For more details, see the repository.

[Snake Console Game][snakegame] | [Game loop][snakecode]

</details>

## More projects

<details>
<summary><strong>Data analysis, signals and AI safety</strong> – Five projects</summary>

[![A 2 Hz sine wave, a phase-shifted 5 Hz sine wave of amplitude 0.7, and their sum over one second.](assets/signals.png)][signals]

**[Signal modeling][signals]** · The plot uses the first example in [main.py][signalexample]. I combine two sine waves at 2 Hz and 5 Hz with a phase offset of π/4 on the second. The library also handles discrete and complex signals and computes root mean square values.

**[Gym experience prediction][gym]** – I trained a random forest to estimate experience level from training and workout data. The Streamlit app lets you enter a training routine and see the predicted level.

**[Health and lifestyle dashboard][dashboard]** – Explore how two measurements vary together, inspect the distribution of a single variable or explore a correlation heatmap.

**[Local LLM chat][ollama]** – A browser interface for Ollama. Adjust sampling temperature and revisit previous conversations stored locally in the browser.

**[Technical AI Safety mind maps][maps]** – Start with the [course overview][coursemap] or zoom in on [agent evaluations][evalmap] to explore how the topics connect.

</details>

<details>
<summary>Shhh! 🤫 Lab works for those who just knows... Web development, PHP, Java & more</summary>
  
<strong>Web development and other study works</strong> – From browser events to PHP and MySQL

**[PHP and MVC][web]** | **[HTML, CSS and JavaScript][html]** | **[PHP labs][php]** | **[PHP and MySQL][mysql]**

</details>

## Languages and tools

![Python](assets/badges/python.svg)
![PyTorch](assets/badges/pytorch.svg)
![OpenCV](assets/badges/opencv.svg)
![scikit-learn](assets/badges/scikitlearn.svg)
![NumPy](assets/badges/numpy.svg)

<details>
<summary>More languages and tools</summary>

**Data analysis and visualization**

![pandas](assets/badges/pandas.svg)
![Matplotlib](assets/badges/matplotlib.svg)
![Jupyter](assets/badges/jupyter.svg)
![Streamlit](assets/badges/streamlit.svg)

**Systems and graphics**

![C](assets/badges/c.svg)
![C++](assets/badges/cplusplus.svg)
![Bash](assets/badges/gnubash.svg)
![Linux](assets/badges/linux.svg)
![Open MPI](assets/badges/openmpi.svg)
![Xlib](assets/badges/xdotorg.svg)

**Development tools and APIs**

![WinAPI](assets/badges/windows.svg)
![OpenGL](assets/badges/opengl.svg)
![GCC](assets/badges/gnu.svg)
![CMake](assets/badges/cmake.svg)
![Qt](assets/badges/qt.svg)
![Visual Studio](assets/badges/visualstudio.svg)

**Apps and games**

![Kotlin](assets/badges/kotlin.svg)
![Jetpack Compose](assets/badges/jetpackcompose.svg)
![Java](assets/badges/java.svg)
![Android Studio](assets/badges/androidstudio.svg)
![C#](assets/badges/csharp.svg)
![Unity](assets/badges/unity.svg)

**Web and backend**

![FastAPI](assets/badges/fastapi.svg)
![Redis](assets/badges/redis.svg)
![PHP](assets/badges/php.svg)
![JavaScript](assets/badges/javascript.svg)
![HTML](assets/badges/html5.svg)
![CSS](assets/badges/css.svg)

</details>

---

## 📊 GitHub Activity Moment
Ohh, that snake ate all my activity!1! How terrible😥

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xImDoctor/xImDoctor/output/github-contribution-grid-snake-dark.svg">
  <img src="https://raw.githubusercontent.com/xImDoctor/xImDoctor/output/github-contribution-grid-snake.svg" alt="A snake eating squares on the GitHub contribution graph">
</picture>

---

<!-- Removed because badge does not work now -->
<!--
## ✌️ Some stats & achievements btw 

<div align="center">
<p><a href="https://github.com/ryo-ma/github-profile-trophy"><img src="https://github-profile-trophy.vercel.app/?username=ximdoctor&theme=onestar&no-frame=true&rank=SECRET,SSS,SS,S,AAA,AA,A,B,C" alt="ximdoctor" /></a></p>
-->

<p align="center"><img src="https://komarev.com/ghpvc/?username=ximdoctor&label=Profile%20views&color=0e75b6&style=flat" alt="ximdoctor" /></p>

<div align="center"><i>By <i>Andrew 'ImDoctor'</i> with ❤️</i></div>


[portfolio]: https://ximdoctor.github.io
[hand]: https://github.com/xImDoctor/hand-crnn-app
[math]: https://github.com/xImDoctor/hme-recognition-app
[gym]: https://github.com/xImDoctor/gym-experience-prediction
[signals]: https://github.com/xImDoctor/signal-modeling
[dashboard]: https://github.com/xImDoctor/streamlit-dashboard
[ollama]: https://github.com/xImDoctor/LLM-integration
[mentor]: https://github.com/xImDoctor/determining-the-degree-of-involvement
[bench]: https://github.com/xImDoctor/propagate-bench
[maps]: https://github.com/xImDoctor/tech-ai-safety-mindmap
[engine]: https://github.com/xImDoctor/AndEngine
[flotilla]: https://github.com/xImDoctor/Flotilla
[maze]: https://github.com/xImDoctor/xlib-maze-game
[snakegame]: https://github.com/xImDoctor/SnakeConsoleGame
[circuits]: https://github.com/xImDoctor/teach-training
[html]: https://github.com/xImDoctor/html-css-js-labs
[web]: https://github.com/xImDoctor/web-labs
[php]: https://github.com/xImDoctor/php-labs
[mysql]: https://github.com/xImDoctor/mySQL-php-app
[renderer]: https://github.com/xImDoctor/AndEngine/blob/main/demo-img/GLRenderer.gif
[lab]: https://ximdoctor.github.io/teach-training/
[ray]: https://github.com/xImDoctor/AndEngine/blob/main/Engine/RaycastEngine/RaycastEngine.cpp
[consoleclip]: https://github.com/xImDoctor/AndEngine/blob/main/demo-img/MapRenderer.gif
[bot]: https://github.com/xImDoctor/Flotilla/blob/main/app/src/main/java/com/imdoctor/flotilla/presentation/screens/game/ai/MediumAI.kt
[board]: https://github.com/xImDoctor/Flotilla/blob/main/app/src/main/java/com/imdoctor/flotilla/presentation/screens/game/GameBoardComponents.kt
[server]: https://github.com/xImDoctor/xlib-maze-game/blob/main/maze-game/server.c
[client]: https://github.com/xImDoctor/xlib-maze-game/blob/main/maze-game/client.c
[mazeclip]: https://github.com/xImDoctor/xlib-maze-game/blob/main/demo-img/game-play-demo.gif
[snakecode]: https://github.com/xImDoctor/SnakeConsoleGame/blob/main/snakeByMethods/snakeByMethods.cpp
[signalexample]: https://github.com/xImDoctor/signal-modeling/blob/main/main.py
[coursemap]: https://ximdoctor.github.io/tech-ai-safety-mindmap/ai-safety-markmap.html
[evalmap]: https://ximdoctor.github.io/tech-ai-safety-mindmap/week-4-markmap.html
[mvc]: https://github.com/xImDoctor/web-labs/blob/main/lab2/mvc/controllers/controller.php
