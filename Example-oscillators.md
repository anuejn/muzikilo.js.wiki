Saw wave
```
const saw = (f) => {
    return this["saw"+f] = (this["saw"+f] + 1/44100 * f)%1
}
```

Sine modulated with detuned (octave lower) saw
```
const crunch = (f) => {
    return sin(this["osc"+f] += 1/44100 * 2 * PI * f * saw(f*0.508)) 
}
```