Sine wave
```js
const sine = (name, f) => {
    return sin(this["sine_" + name] += 1/44100 * 2 * PI * f) 
}
```

Saw wave
```js
const saw = (name, f) => {
    return this["saw_" + name] = (this["saw_" + name] + 1/44100 * f) % 1
}
```

Square wave
```js
const square = (name, f) => {
    var v = (this["square_" +  name] = this["square_" + name] + 1/44100 * f) % 1
    return v > 0.5 ? 1 : 0
}
```

Sine modulated with detuned (octave lower) saw
```js
const crunch = (name, f) => {
    return sin(this["crunch_" + name] += 1/44100 * 2 * PI * f * saw(f * 0.508)) 
}
```

8-bit-like sine and saw
```js
const chip_x = (osc, f) => {
    return Math.floor((osc(f) * 5)) / 5
}

const chip_sine = chip_x.bind(this, sine)
const chip_saw = chip_x.bind(this, saw)
```