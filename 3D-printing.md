## 1. Slicing

- You can find the STLs [here]() or within the `stl/` directory, I would prefer you download from Printables.com though. You can slice them in whatever preferred slicer you use, I use PrusaSlicer. <br>

- For all STLs/3mfs **APART** from `enclosure.stl` you can print them without supports, there was no escaping it but you will need to paint on some supports at the port void as seen here:

<p align=center>
<img width="750" height="500" alt="Screenshot 2025-09-14 151528" src="https://github.com/user-attachments/assets/c5c830d3-b00d-4a39-a5f3-cfe63c110cb7" />
</p>

- For settings, I printed them all at `0.2mm layer height` with a 0.4mm brass nozzle, in `PLA` with `10% infill` on a Prusa MK4S. 

> These prints were made with the calibration of *MY* MK4S, yours may produce worse/better results so I would print `keyplate.stl` and `pico_plate.stl` files and check fitment with them and scale +-1% on the remaining parts to ensure a good fit.

---

## 1.1 Embossing Text

- For the Keycaps, I have included a single, non-customised version. As I don't know what you will want to assign each key I thought this would be best, you can use your slicer's negative volume feature to create shapes or add text to the underside of the keycap depending on your preference. 

- To use this feature (provided your slicer is based on PrusaSlicer), `Right-click on your desired keycap`, then `Hover over "add negative volume"` and select your shape/text. The font used on the rest of the STLs I have provided are using the `Power Red And Green` font if you want to match them :)

- You should then have a result that looks like this:

<p align=center>
<img width="500" height="450" alt="image" src="https://github.com/user-attachments/assets/505fd48e-d0da-4e05-8550-fbbbf33ae314" />
</p>

- You can then add whatever embossing you like

- Set these to print with your desired angled spacer (I.e., 10.3, 20.8 or 30 degree) 

> You may get a warning about bed adhesion problems, you *should* be able to ignore this unless your print bed is scratched or have problems with bed adhesion anyway

---

## 1.3 Completed prints:

- With everything printed, it should all look something like this (depending on which spacer(s) you printed)

<p align=center>
<img width="500" height="750" alt="image" src="https://github.com/user-attachments/assets/ea03b857-9c73-4ef8-b67b-c8f8183cb9d2" />
</p>

- Now it's onto [soldering](https://github.com/naomisilver/weekey/wiki/soldering-and-wiring)
- Or back to [Home](https://github.com/naomisilver/weekey/wiki/home)