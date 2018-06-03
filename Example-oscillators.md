Sine wave
```javascript
const sine = (f) => {
    return sin(this["sine"+f] += 1/44100 * 2 * PI * f) 
}
```

Saw wave
```javascript
const saw = (f) => {
    return this["saw"+f] = (this["saw"+f] + 1/44100 * f)%1
}
```

Sine modulated with detuned (octave lower) saw
```javascript
const crunch = (f) => {
    return sin(this["osc"+f] += 1/44100 * 2 * PI * f * saw(f*0.508)) 
}
```

Chord
```javascript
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
