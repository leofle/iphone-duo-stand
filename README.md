# iPhone Duo stand

A one-piece desk stand for the iPhone Duo, folded or fully open. Two curved supports hold the phone at a 22° recline, with an opening for a USB-C cable.

<p align="center">
  <img src="preview.png" width="480" alt="Teal stand with two arched supports, rounded retaining lips and a U-shaped base">
</p>

**[3MF](duo.3mf)** · **[STL](duo.stl)** · [3D model (GLB)](duo.glb) · [Sculta source](duo.sculta) · [Parametric design](design.py)

## Preview and print

Download [viewer.html](viewer.html) and open it locally to rotate the model and switch between folded and open phone mockups. The teal stand is the only printed part.

Load [duo.3mf](duo.3mf) at 100% scale or import [duo.stl](duo.stl) in millimetres. Both files contain the stand geometry. Slice with the correct printer, nozzle, plate and material settings. Print upright on the flat U-shaped base. The two arches close over short spans. Check the slicer preview there and beneath the front lips for any supports your printer needs. Smooth rough contact edges before use.

## Fit

The stand measures 68 × 94 × 95.5 mm. Center the phone on both shelves with the USB-C edge down. The back rests 22° from vertical. The shelves slope toward the back and have 15 mm of depth, with small radii at the corners. Allow some clearance for a case or pads. The gap between the arms is 24 mm and the base opening is 20 mm wide.

The mockups use [Apple’s iPhone Duo dimensions](https://www.apple.com/iphone-duo/specs/), 84.1 × 117.8 × 11.3 mm folded and 164.6 × 117.8 × 5.2 mm open. They omit the camera bump, hinge details, accessories and case. Physical fit, stability and cable clearance have not been tested.

## Editing

The model uses Python 3 and [Sculta](https://github.com/wrong-nebula/sculta) via Node.js and npx.

Edit the dimensions in [design.py](design.py) and run the following commands from this folder. The first command overwrites duo.sculta. Skip it if you edited the Sculta file directly.

```sh
python3 design.py
npx -y sculta-3d@0.4.6 eval --strict --unit mm --out duo.3mf --render preview.png --size 1024 --view iso duo.sculta
npx -y sculta-3d@0.4.6 eval --strict --unit mm --out duo.stl duo.sculta
npx -y sculta-3d@0.4.6 eval --strict --unit mm --out duo.glb duo.sculta
```

The offline viewer embeds the original model. Inspect custom versions in the regenerated preview or GLB.
