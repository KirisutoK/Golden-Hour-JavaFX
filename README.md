# 🌅 JavaFX Art 01

A sunset over the sea, **built with Java code** using JavaFX. I started by drawing the whole scene with shapes (the sky, sea, sun and clouds), then polished it with images I drew myself. The sun's radiance and its reflection on the water are fully coded. Two buttons shift the colors of the whole scene, and background music loops while it runs.

I made this for a class art contest at Finger Lakes Community College (April 2026).

![JavaFX Art 01 screenshot](screenshot.png)

---

## Features

- **Built with shapes first:**
    - Sky base and sea base made from rectangles with radial gradients
    - The sun, made from a circle with its own gradient and outline
    - Clouds built from groups of ellipses
- **Coded radiance:** the sun's glow comes from radial gradients, and its reflection on the water is built from about 80 thin ellipses.
- **Polished with images:** birds, tree branches, rocks, water ripples and lighting, and sky shadows, drawn in Krita and layered on top of the shapes.
- **Color shift buttons:** `>` and `<` change the hue of the whole scene in 10 steps, with a counter in the bottom-left corner.
- **Background music** that loops forever (see [Music](#music)).
- **Text effects:** the counter uses a drop shadow.

---

## Java & JavaFX Concepts

| Concept | Where it's used |
|---------|-----------------|
| `Application`, `Stage`, `Scene`, `Pane` | The window and the layout everything is drawn on |
| Shapes (`Rectangle`, `Circle`, `Ellipse`) | The base scene: sky, sea, sun and clouds |
| `RadialGradient` + `Stop` | The radiance: color blending for the sky, sun and sea |
| 2D arrays + for-each loops | Storing the position and size of every reflection line and cloud piece |
| `Image` + `ImageView` | Layering the hand-drawn polish (birds, trees, rocks, ripples, lighting, shadows) |
| `Media` + `MediaPlayer` | Looping background music |
| `Button` + lambda event handlers | The `<` and `>` color buttons |
| `ColorAdjust`, `DropShadow` (effects) | Hue shifting and the counter's shadow |
| `try/catch` | Keeps the program running if the music file is missing |

---

## Project Structure

```
JavaFX-Art-01/
├── Main.java              # The whole program (scene, buttons, music)
├── VM_Options.txt         # Credits + the VM options needed to run it
├── Images/
│   ├── TerrainBackground.png  # Rocks in the background
│   ├── SeaLighting.png        # Water ripples and lighting
│   ├── CloudLighting.png      # Sky shadows on the clouds
│   ├── TreeBranches.png
│   ├── Terrain.png            # Rocks in the front
│   ├── Birds.png
│   ├── Base.jpg
│   └── Stuff.kra          # Krita file with all the drawing layers
└── README.md
```

---

## How to Run

### Step 1: Install Java
You need the **Java Development Kit (JDK) 24 or newer**. This project uses JavaFX 26, which requires JDK 24 or later. **JDK 25** is a good choice.

1. If you don't have it, download a free JDK from [Adoptium](https://adoptium.net/) and install it. On Windows, make sure **"Set JAVA_HOME"** and **"Add to PATH"** are checked.
2. Check that it worked by opening a terminal and running:
   ```bash
   java -version
   javac -version
   ```
   Both should print a version number (24 or higher).

### Step 2: Download JavaFX
Java doesn't include JavaFX, so you need to download it separately.

1. Go to [gluonhq.com/products/javafx](https://gluonhq.com/products/javafx/) and download the **SDK** for your system (JavaFX 26, your OS, x64).
2. Unzip it somewhere easy to find, like `C:\JavaFX\javafx-sdk-26`.
3. Remember the path to its **`lib`** folder (for example `C:\JavaFX\javafx-sdk-26\lib`). You'll need it in Step 4.

### Step 3: Download the project
Choose one:

- **With Git:**
  ```bash
  git clone https://github.com/KirisutoK/JavaFX-Art-01.git
  cd JavaFX-Art-01
  ```
- **Without Git:** on this page, click the green **Code** button → **Download ZIP**, then unzip it.

### Step 4: Run it

> **Important:** run the program **from the project folder**. The images are loaded from the `Images/` folder, so starting it from anywhere else shows a blank scene.

#### Option A: IntelliJ IDEA
1. **File → Open** → select the project folder → **OK**.
2. If IntelliJ asks for a JDK, click **Setup SDK** and choose JDK 24 or newer.
3. Add JavaFX: **File → Project Structure → Libraries → + → Java** → select the JavaFX **`lib`** folder → **OK** → **Apply**.
4. Right-click **Main.java** → **Run 'Main.main()'**. It will fail the first time. That's expected.
5. Go to **Run → Edit Configurations → Main → Modify options → Add VM options**, and paste this (replace the path with your `lib` folder):
   ```
   --module-path "C:\JavaFX\javafx-sdk-26\lib" --add-modules javafx.controls,javafx.media --enable-native-access=javafx.graphics,javafx.media
   ```
6. Click **Run** again. The window opens.

#### Option B: VS Code
1. Install the **Extension Pack for Java** from the Extensions tab.
2. **File → Open Folder** → select the project folder.
3. Add JavaFX: in the **Java Projects** panel (bottom left), open **Referenced Libraries** → **+** → select all the `.jar` files in the JavaFX `lib` folder.
4. Open the **Run and Debug** tab → **create a launch.json file** → **Java**, and add this line to the `Main` configuration (replace the path with yours):
   ```json
   "vmArgs": "--module-path \"C:/JavaFX/javafx-sdk-26/lib\" --add-modules javafx.controls,javafx.media --enable-native-access=javafx.graphics,javafx.media"
   ```
5. Open **Main.java** and click **Run**.

#### Option C: Command Line (CMD / PowerShell / Terminal)

**1. Open the command line**
- **Windows:** press the **Windows key**, type `cmd`, and press **Enter**.
- **macOS:** press **Cmd + Space**, type `Terminal`, and press **Enter**.

**2. Copy the path of the project folder**
- **Windows:** in File Explorer, right-click the project folder → **Copy as path**.
- **macOS:** in Finder, right-click the folder, hold **Option**, and click **Copy as Pathname**.

**3. Go to the folder** with `cd`, then paste the path (keep the quotes in case the path has spaces):
```bash
cd "C:\Users\YourName\Downloads\JavaFX-Art-01"
```
> **Windows:** if the folder is on a different drive (like `D:`), use `cd /d "D:\path\to\JavaFX-Art-01"`.

**4. Compile** the code (replace the path with your JavaFX `lib` folder):
```bash
javac --module-path "C:\JavaFX\javafx-sdk-26\lib" --add-modules javafx.controls,javafx.media -encoding UTF-8 Main.java
```
If it worked, nothing is printed and a new `Main.class` file appears.

**5. Run** the program:
```bash
java --module-path "C:\JavaFX\javafx-sdk-26\lib" --add-modules javafx.controls,javafx.media --enable-native-access=javafx.graphics,javafx.media Main
```
A 700×700 window titled **"Christ Aerjil Dampog Coding Art"** opens with the sunset scene. To quit, close the window.

### Troubleshooting

| Problem | Fix |
|---------|-----|
| `'java' / 'javac' is not recognized` or `command not found` | Java isn't installed or isn't on your PATH. Reinstall the JDK with "Add to PATH" checked, then **close and reopen** the terminal. |
| `package javafx.application does not exist` | JavaFX isn't connected. Check that `--module-path` points to the JavaFX **`lib`** folder (IntelliJ: re-add it under Project Structure → Libraries). |
| `JavaFX runtime components are missing` | The **run** command or IntelliJ's VM options are missing `--module-path` and `--add-modules`. See Step 4. |
| `UnsupportedClassVersionError` | Your JDK is too old for JavaFX 26. Install JDK 24 or newer. |
| The window opens but the drawings are missing | You ran it from a different folder. `cd` into the project folder and run it again. |
| `Audio file not found` in the console | Normal. The music isn't included (see below). The scene still works without it. |

---

## How to Use

- Click **`>`** to shift the scene's colors one step (up to 10).
- Click **`<`** to shift back toward the original sunset.
- The number in the **bottom-left corner** shows which step you're on.

---

## Music

The background song, *In the Pool* from the *Chainsaw Man* Reze Arc, is **not included** in this repo because it's copyrighted. To hear it with the scene:

1. Get your own copy of the song.
2. Name it `InThePool_ChainsawMan(RezeArc).mp3` and put it in the project folder, next to `Main.java`.

Listen here: [In the Pool (YouTube)](https://youtu.be/CM6qCGP9t6k)

---

## Roadmap

- [ ] Animate the water (moving left to right)
- [ ] Animate the tree branches

---

## Credits

- **BroCode** and **Claude (AI)** for helping me learn `MediaPlayer` and JavaFX effects.
- **Riley** for the button idea.

---

## 👤 Author

**Christ Aerjil C. Dampog**, Computer Information Systems student at Finger Lakes Community College
GitHub: [@KirisutoK](https://github.com/KirisutoK)