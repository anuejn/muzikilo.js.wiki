Sine wave
```js
const sine = (f) => {
    return sin(this["sine"+f] += 1/44100 * 2 * PI * f) 
}
```

Saw wave
```js
const saw = (f) => {
    return this["saw"+f] = (this["saw"+f] + 1/44100 * f)%1
}
```

Square wave
```js
const square = (f) => {
    var v = (this["square"+f] = this["square"+f] + 1/44100 * f) % 1
    return v > 0.5 ? 1 : 0
}
```

Sine modulated with detuned (octave lower) saw
```js
const crunch = (f) => {
    return sin(this["osc"+f] += 1/44100 * 2 * PI * f * saw(f*0.508)) 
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