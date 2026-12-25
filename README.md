# 🎬 ASCII Reel Studio

Turn your photos and videos into moving text art. A fun side project for anyone who thinks pictures look better made of `@#%*+=-:.`

**Live demo:** https://ascii-reel-studio-wine.vercel.app/

## ✨ What it does

- Converts a photo or video into ASCII art in your browser
- Keeps the shape of your image, so portraits stay whole
- Motion effects: Cinematic Zoom (default), Fade In, Slide Up, Scan Beam, Wave, Float, Glitch, Character Rain, Assemble and more
- Adjustable resolution, contrast, brightness and character set
- Saves your creation as PNG or `.webm`
- Generates Python scripts (`eye.py` and `color_eye.py`) to play it on your computer

## 🚀 How to use

1. Open the live demo.
2. Upload a photo or video.
3. Pick a style and effect.
4. Save it, or grab the Python code.

## 🐍 Run the Python version

Put your media file in the same folder as the script, then run:

```bash
pip install opencv-python pygame numpy
python eye.py
```

Use `python color_eye.py` for the colour script. Press `Esc` to quit. Set `EXPORT_MP4 = True` in the script to save an MP4.

## 🛠️ Built with

HTML, JavaScript, Canvas, Tailwind CSS, Lucide icons, and Python (OpenCV, Pygame, NumPy) for the scripts.

## 🤝 Contributing

Ideas and pull requests are welcome. Add a new effect, a new character set, or something delightfully weird.

---

Made for fun. If it made you smile, leave a ⭐
