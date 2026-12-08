# ARKit Wolf

Puts a 3D wolf in your room with ARKit, and covers the floor it detects with grass.

![Swift](https://img.shields.io/badge/Swift-4-F05138) ![Frameworks](https://img.shields.io/badge/Frameworks-ARKit%20%7C%20SceneKit-0071E3)

## What it covers

- Loading a 3D model (`wolf.dae`) into a SceneKit scene
- Finding horizontal surfaces with `ARWorldTrackingConfiguration`
- Drawing a textured plane over each detected surface
- Updating and removing planes as ARKit learns more about the room

## Getting started

You need a Mac with Xcode and a device that supports ARKit.

```bash
git clone https://github.com/m7amdelbana/arkit-wolf-object.git
cd arkit-wolf-object
open "Wolf.xcodeproj"
```

Choose your own team under **Signing & Capabilities**, connect an iPhone or iPad, and press **⌘R**. ARKit does not run in the simulator. Move the device slowly over a well-lit floor until the grass appears.

## Project structure

```text
Wolf/
  Module/ViewController.swift        AR session, planes and model
  Resources/art.scnassets/wolf.dae   3D model
```

## See also

[arkit-earth-object](https://github.com/m7amdelbana/arkit-earth-object) is a simpler example with a textured sphere.

## Author

**Mohamed Elbana** · [GitHub](https://github.com/m7amdelbana) · [LinkedIn](https://www.linkedin.com/in/mohamed-elbana-a5a214ab)

Questions and suggestions are welcome: please open an issue.
