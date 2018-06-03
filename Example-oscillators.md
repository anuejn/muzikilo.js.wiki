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

Chord
```js
// chord(69, true)
const chord = (base, moll) => {
    var v = 0
    const offs = [0,moll ? 2:3,7]
    for (var off of offs) {
        v += crunch(freq(base + off))
    }
    return v/offs.length
}
```
