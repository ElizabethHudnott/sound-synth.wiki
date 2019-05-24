# Methods & Properties of Synth.Sample Objects
Some methods modify the sample "in place", that is, they overwrite the previous sample data, while others leave the original sample unchanged and return a new `Synth.Sample` object.

Category | Applies To
-|-
Modification in place | `amplify()`, `removeOffset()`, `reverse()`
Returns a new sample | `chord()`, `clone()`, `pingPong()`
Returns some other value / Read-Only property | `amplitude`

# Methods & Properties of Synth.SampledInstrument Objects