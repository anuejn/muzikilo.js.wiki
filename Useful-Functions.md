Get the frequency of a midi note.
```js
const freq = noteNumber => Math.pow(2, (noteNumber - 69) / 12) * 
```

Get a simple chord for a midi note (needs sine)
```js
// chord(69, true, sine)
const chord = (base, moll, osc) => {
    var v = 0
    const offs = [0,moll ? 2:3,7]
    for (var off of offs) {
        v += osc(freq(base + off))
    }
    return v/offs.length
}
```