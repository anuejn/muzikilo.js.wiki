## "Chiptune Yolo", [@anuejn](https://github.com/anuejn), Aug 20, 2020
```javascript
const = random () => Math.random() * 2 - 1;
const {sin, floor} = Math;
const TAU = 2 * Math.PI;
this.t += 1/44100;
const t = this.t;

this.rel_t += 1 / 44100 * knobs.speed * 10
const n_tel = n => this.rel_t % n / n


const base_base = [0, 4, 6, 7][floor(n_tel(64 * 4) * 4)]
const base = [60, 65, 58, 70][floor(n_tel(64) * 4)] + base_base
const dist = (name, sample) => Math.abs(sample * 10 * knobs[name + "dist"]) > 1 ? 1 : sample * 10 * knobs[name + "dist"]
const patterns = {
    0: "x_x_x___",
    4: "x___x___",
    6: "x_x_x_xx",
    7: "x_xxxxxx",
}

const freq = noteNumber => Math.pow(2, (noteNumber-69) / 12) * 440

return (
    + dist("beat", random() * (1 - n_tel(1)) * (patterns[base_base][floor(n_tel(8) * 8)] === "x" ? 1 : 0) * knobs.beat_volume)
    + dist("melody", sin(t * TAU * freq([0, 4, 6, 7][floor(n_tel(8) * 4)] + base))) * knobs.melody_volume * ((1 - n_tel(1)) / 2 + 0.5)
    + dist("bass", sin(t * TAU * freq(base - 12))) * knobs.bass_volume * ((1 - n_tel(16)))
)

```

## "Simple Composition", [@anuejn](https://github.com/anuejn), Jun 9, 2018
```javascript
this.t += 1/44100

const fs = [440, 660, 330, 440, 220, 330, 660, 0]
const melody = Math.sin(
        this.t * Math.PI * 2
        * fs[Math.floor(this.t*2 % fs.length)] // pick the right frequency
    )
    * (1-this.t*3%1) // modulate the volume

const beatPattern = 'xx x xxx'
const beat = Math.random()
    * (1-(this.t + (1/3))*3%1) // modulate the volume
    * (beatPattern[Math.floor(this.t * 3 % beatPattern.length)] === 'x' ? 1 : 0) // do the beat or not according to the pattern


return melody + beat
```

