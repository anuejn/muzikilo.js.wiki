Saw wave
```
const saw = (f) => {
    return this["saw"+f] = (this["saw"+f] + 1/44100 * f)%1
}
```

