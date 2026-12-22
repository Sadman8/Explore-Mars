<h1 align="center">Explore: Mars</h1>

<p align="center"><b>Drive the Perseverance rover across Jezero Crater, right in your browser.</b></p>

<p align="center">
  <a href="https://explore-mars1.netlify.app"><img src="https://img.shields.io/badge/Play_now-c2410c?style=for-the-badge" alt="Play now"/></a>
</p>

<p align="center">
  <a href="https://explore-mars1.netlify.app"><img src="docs/menu.jpg" width="100%" alt="Main menu with the Perseverance rover standing on the Martian surface"/></a>
</p>

## The mission

Land in Jezero Crater, find three kinds of rock and soil, and bring their story home. Navigate to each science target, stop the rover, collect a sample and photograph what you find.

- **Drive a six-wheel rover** with separate front and rear steering
- **Collect three geological samples** at marked science targets
- **Take photographs** and keep them in your mission archive
- **Watch the conditions:** battery, temperature, wind, atmosphere and local Mars time
- **Manage your power** by stopping to recharge
- **Switch between four cameras** and aim the mast camera yourself

<p align="center">
  <img src="docs/gameplay.jpg" width="100%" alt="In-game view of the rover with the navigation map, battery, weather and controls"/>
</p>

## Controls

| Key | Action |
|:--|:--|
| `W` / `S` | Drive forward / reverse |
| `Q` / `E` | Steer the front wheels left / right |
| `A` / `D` | Steer the rear wheels left / right |
| Arrow keys | Pan and tilt the mast camera |
| `C` | Change camera |
| `P` | Take a photograph |
| `R` | Collect a sample (stop the rover first) |
| `H` | Show or hide the controls |
| `Esc` | Pause or resume |

**Tip:** steer the front and rear wheels in opposite directions for a tighter turn.

## Play it

The easiest way is online: **[explore-mars1.netlify.app](https://explore-mars1.netlify.app)**. Use a desktop browser with WebGL 2 and a keyboard. Headphones are recommended.

To run your own copy, clone the repository and serve the folder:

```bash
git clone https://github.com/Sadman8/Explore-Mars.git
cd Explore-Mars
python3 -m http.server 8000
```

Then open <http://localhost:8000/explore-mars-html.html>. The whole game is in that one file (about 18 MB), so there is nothing to install or build.

## Good to know

- Built with **JavaScript**, **Three.js** and **WebGL 2**.
- Photographs, samples and mission logs stay in your own browser.
- Some details are changed for gameplay. For example, the solar charging is fictional: the real Perseverance runs on a nuclear power source (an RTG).

## Credits

Created by [Shadman Hussain Shahib](https://github.com/Sadman8) with **ExoByte Squad**.

Found a bug or have an idea? [Open an issue](https://github.com/Sadman8/Explore-Mars/issues). If you enjoyed the drive, a star helps other people find it.
