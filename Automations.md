An automation lets you configure a parameter so that it's value changes automatically as the tempo of the music speeds up or slows down.

Automations are attached to instruments. You may wish to create a new instrument specifically to have somewhere to attach automations to.

````javascript
myInstrument = new Synth.Instrument(name);
system.instruments[n] = myInstrument;
````

Automations can also be attached to sampled instruments.

Now we create the automation.

````javascript
lfoAutomation = new Synth.TempoAutomation(6, 15, 12, 4);
myInstrument.tempoAutomations.set(Synth.Param.LFO1_RATE, lfoAutomation);
````

This configures an automation so that when the line time is set to six steps then the rate of LFO 1 is automatically set to 15Hz and when the line time is twelve steps then the frequency will be 4Hz.

Finally, we activate the automation by activating the instrument.

````javascript
set(Synth.Param.INSTRUMENT, n + 1);
````

Once the automation is active, if we then manually set the `Synth.Param.LFO1_RATE` parameter to have a new value in the usual way, say we set it to 1.3, then every value on the automation line will be multiplied by 1.3. Thus, when the line time is six steps then the frequency of LFO 1 will be 15×1.3 = 19.5Hz and not 1.3Hz as it would be if the parameter were set without any automation active.

To stop the automation from functioning, switch to a different instrument. Setting the `Synth.Param.INSTRUMENT` parameter to 0 always activates a plain synthesizer without any automations.

Automation calculations are performed after [macro](Macros) calculations.