Get the frequency of a midi note.
```javascript
const freq = noteNumber => Math.pow(2, (noteNumber - 69) / 12) * 440;
```