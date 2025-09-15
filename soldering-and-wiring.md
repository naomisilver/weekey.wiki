## 2. Placing your buttons in

- Fitment on the key switches should be perfect, the hole is 14x14x1.6mm and it should click in. 

<p align=center>
<img width="675" height="500" alt="Untitled-1" src="https://github.com/user-attachments/assets/29a5a1e2-5c64-4bf3-91d6-1e0f3f10143d" />
</p>

> while not detrimental, to save you a headache in soldering, place the switches in with the pin orientation facing right (when looking from underneath, like in the right image above)

- Once you have them placed in, it should look like this:

<p align=center>
<img width="675" height="500" alt="Untitled-1" src="https://github.com/user-attachments/assets/e348537e-534d-4a87-a56b-d9b2d8abbc5b" />
</p>

- Now it's time for your keycaps, place them on and then it should look like this:

<p align=center>
<img width="675" height="900" alt="Untitled-1" src="https://github.com/user-attachments/assets/150692a0-478f-4001-8ca4-329f6e127cca" />
</p>

## 2.1 Soldering the switches and ground

- We need to solder the grounds for each row of switches, it doesn't matter which pin you use for ground as switches don't have a polarity.

- These ground wires **NEED** to soldered pointing to the right (when viewing from underneath) to make sure they fit into the cut-out in the pico plate 

- It should look like this:

<p align=center>
<img width="675" height="900" alt="Untitled-1" src="https://github.com/user-attachments/assets/1c3d59cc-db8d-430e-a534-7f8ea73c46f7" />
</p>

> Instead of stripping 3 small sections of my solid core wire, I just stripped the entire casing. You don't need to do it but it's easy this way.

---

- With the ground connections soldered, it's onto the signal wires.

- Soldering right to left (as viewed from the bottom) you should end up with an assembly that looks a little something like this:

<p align=center>
<img width="675" height="900" alt="Untitled-1" src="https://github.com/user-attachments/assets/207396c2-a564-467c-bec1-99a8d6fbb1ef" />
</p>

> I didn't take a picture without the pico plate installed, sorry :P

---

- With the all wires soldered to the pins of the switches, it's time to place the Pico plate into place with the void facing to the right (when viewed from the bottom) so it looks like the picture above.

- If you opted for the polyimide tape, then place some in where the Pico will be placed. You want to line up the the mounting stem in the top with the gap between Pin 2 and the ground pin of the pico for the best fitment. If you want to potentially take the Pico out in the future, use something more temporary but a couple dabs of CA glue will keep it in place. It should then look like this:

<p align=center>
<img width="675" height="900" alt="Untitled-1" src="https://github.com/user-attachments/assets/9a67fd6e-2462-47f3-9f93-c7bae54a9f78" />
</p>

- Additionally, I used a small cut-off of strip board to make a ground rail. You could solder the bare wires directly to the Pico, a ground rail just makes it a little more convenient.

> The pico plate is designed to fit *very* snuggly on the mounting stems, however it would benefit from a tiny amount of CA glue just to keep it secure, you can skip this bit, it is your choice.

---

## 2.2 soldering to the Pico/MCU

- A wiring diagram can be seen here (where, when viewed from above, the switches are order 1-9):

<p align=center>
<img width="3000" height="650" alt="Untitled-1" src="https://github.com/user-attachments/assets/a3bceb42-a4ff-415c-95c1-775f9f59dc33" />
</p>

> graphic design is my passion B)

---

- Once those are soldered to the Pico it should look something like this:

<p align=center>
<img width="675" height="900" alt="Untitled-1" src="https://github.com/user-attachments/assets/e7bd779a-fefd-4c52-90ff-579e37102511" />
</p>

- Now is when you should check the continuity between ground all of your signal connections to ensure you've not bridged anything and check that you haven't broken a solder joint on any of the switch pins. 

- Before you go ahead and close it up, it's time for the firmware on the Pico.

---

- Onto [firmware](https://github.com/naomisilver/weekey/wiki/firmware)
- Back to [Home](https://github.com/naomisilver/weekey/wiki/home)