# Friend Party! 🎉

A fun, interactive typing game for kids. Type your friends' names and watch them join the party!

## Features
- **Typing Practice**: Practice typing names and words in a fun, celebratory environment.
- **Voice Recognition**: Click the 🎤 button and speak a word - the game will recognize it!
- **3D Interactive Cat**: A cute 3D cat mascot that jumps and dances when you complete a word.
- **Dynamic Party**: Every correctly typed word adds a dancing emoji guest to the bottom of the screen.
- **Micro-animations**: Sparkles, confetti, disco lights, and smooth transitions for a magical feel.

## Available Friends & Words
The game recognizes over 100 different words, including:
- **Names**: amelia, olivia, cynthia, isabella, josephine, nizi, noah, etc.
- **Animals**: panda, fox, koala, unicorn, lion, dolphin, etc.
- **Food**: apple, pizza, burger, ice cream, donut, etc.
- **Nature**: tree, star, rainbow, cloud, etc.

## Prerequisites
To see the 3D cat model, you **must** run this project through a local web server. Opening `index.html` directly in your browser (`file://`) will prevent the 3D model from loading due to security restrictions.

## How to Run the Server

### Option 1: Using Python (Simplest)
If you have Python installed, run this command in your terminal:
```bash
python3 -m http.server 8000
```
Then open [http://localhost:8000](http://localhost:8000) in your browser.

### Option 2: Using Node.js (npx)
If you have Node.js installed, you can use `serve`:
```bash
npx serve .
```
Then open the URL provided in the terminal (usually [http://localhost:3000](http://localhost:3000)).

### Option 3: VS Code Live Server
If you use VS Code, you can install the **"Live Server"** extension and click the **"Go Live"** button in the bottom right corner.

## How to Play
1. **Type**: Use your keyboard to type the name shown in the hint.
2. **Talk**: Click the 🎤 button to say a name.
3. **Party**: Hit **Enter** once you've finished typing to see the celebration!

## Project Structure
- `index.html`: The main game file containing all logic and styles.
- `models/`: Contains the 3D cat model and textures.
- `stickers.png` / `unicorn-bg.png`: Game assets.
