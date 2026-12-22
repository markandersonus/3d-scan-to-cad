# 3D scan to CAD: Claude skills

Two Claude skills that turn an AI model into a hands-on CAD coach for 3D printing. They were made for, and featured in, the video **Free, Personalized, "Instructor-Led" Training: How I learned to convert 3D scans to CAD models**.

**Watch the video:** https://youtu.be/zP4Vc7d0gD0

| Skill | What it does |
| --- | --- |
| `fusion-cad-coach` | Coaches you through Autodesk Fusion (or any other AI connected CAD software) step by step: orientation first, a plain goal and the "why" for every step, a diagram, the complete clicks, and a check of your model after each step. Switches to one action at a time when you're lost. |
| `fdm-part-design` | Print-reliability rules checked on every printable part: layer-line strength and orientation, fillets, bed-edge chamfers, designed-out supports, hole fits, FEA on load-bearing parts, and test pieces before the full print. Written for a Bambu Lab X2D in ASA; edit the printer and material sections for yours. |

## Install

1. Download `fusion-cad-coach.zip` and `fdm-part-design.zip` from this repository.
2. In Claude, open **Plugins** in the sidebar, click **Add**, then **Upload plugin**, and upload each ZIP. See [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).
3. For Claude Code, copy each folder to `~/.claude/skills/`.

**Best setup:** connect Claude to Fusion (or any other AI enabled CAD software) through Autodesk Fusion's MCP connector, so it can read your model and check each step. Without it, Claude coaches from your descriptions and screenshots.

## Example prompt

```
I want to learn Autodesk Fusion by designing a real part, not by watching tutorials.

The part: a wall mount (cradle) for my USB hub. The hub drops in from the top
and the cradle screws to the wall with two screws. Cables get plugged and
unplugged a few times a week.

What I have: a 3D scan of the hub, attached as hub_scan.stl (millimetres).
Printer and material: Bambu Lab X2D, 0.4 mm nozzle, ASA.

Coach me through it with the fusion-cad-coach and fdm-part-design skills.
I'm new to Fusion: start with the orientation, explain why before how, show
me a diagram before each step, and check my model after every step. If I say
I'm lost, go one action at a time.
```

Swap in your own part, scan, printer and material. A simple part you actually need is the best first project.

## Credits

- [Slant 3D](https://www.youtube.com/watch?v=3AZWuVRUh2c): designing brims, rafts and supports into the CAD model, and stronger screw holes.
- [Payo](https://www.youtube.com/@Payo-TensileCreator): a great channel for 3D scanning and reverse engineering.

## Disclaimer

These rules come from one person's printer and parts. Check anything load-bearing yourself, and print a test piece first.
