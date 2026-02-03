## Changelog
2.6.0
* Coil spring reverb module.
* Stomp and Punch drum modules.
* Fluencerator: Added chromatic scale
- Vxy: Awoken from the dead. This module is again available in an improved version.
- Mixer6: Sum a lines poly signals smarter.
* Mixer6: Handle polyphony in FX return and when only left or right is plugged in.
* Zod: Rectify stereo before summing and detecting its signal.
* Zod: Fix static noise from noisegate.
* Zod and Non: 15 ms lookahead. Noisegate highest priority in static curve in Zod.
* Zod and Non: Decoupled lookahead buffer from RMS average time.
* Zod and Non: Revert removal of hysteresis, VU meters and Non now again limits same way as Zod.
* Deadband: Polyphonic
* DC: Polyphonic
* Conv: Polyphonic
* Imp: Polyphony.
* Mixer6: Polyphonic.
* Square: Sampled LUT for faster access.
* Rebel: Less cpu usage on lights.
* Digi: Simplified.
* DC: Much more simple and sturdy.
* Vibrato: Less CPU usage.
* Saw: Less CPU usage.
* Mixer6: Better filtering.
* Jette: Use less CPU.
* Vibrato: Use ringbuffer instead of array. Smooth width knob input. Polyphony.
* Rebel: Fixed trigger was broken.
* Bass: Clamp to 12V in case resonance goes nuts.
* Fil: NaN protection.
* Zod: Added 4x Oversampling. Fixed Gain Staging: Now accounts for Makeup Gain to prevent clipping. Replaced non-linear output saturation with hard safety clamp.
* Non: Added 4x Oversampling. Fixed Limiter Overshoot: switched to Feed-Forward topology with instant attack. Replaced queue with static Ring Buffer. Fixed Gain Staging: Limiter now accounts for Makeup Gain to prevent clipping. Replaced non-linear output saturation with hard safety clamp.
* Nap: Polyphony.
* Fil: Made it sound better.
* Fluencerator: Divide by zero protection. Fix polyphony output. Prevent race condition if json saves phrase at same time it being updated.
* Mixer6: Make sure filters run all the time even if their outputs are not used.
* Bass: If accent arrive slightly late, restart the note as accent.
* Amp: Remove SIMD optimization it was flawed.
* Bass: Minor optimization.
* Zod: Use ring buffer instead of queue.
* Square, Saw and Fil: Polyphony.
* Flora: Some optimizations. Better handling of NaN.
* Fluencerator: Polyphony support. Clock input decides number of voices.
* Rebel: Use VCV Racks random generator to avoid freezes.
* Bass: Better protection against NaN in filter.
* Fluencerator: Fixed some memory issues, that could cause popping.
* Jette: Polyphony support
* Oxcart: Polyphony support
* Disee: Stop allocating inside process loop
* Deadband: Width of zero now mean bypass

2.1.0
* Tooltips on more ports.
* Bass: Gate/Trigger button now works also when nothing is connected to output port.
* Imp: Simple EQ.
* Mixer6: A 6-channel mixer with no CV.
* Zod: VuMeters now take less CPU time.
* Zod: Made threshold knobs move when CV is connected.
* Non: Limiter
* DC: Lower the sampling time for processing the AC.
* Slightly prettier screws
* Fil: Overdrive module.
* Nap: Distortion module.
* Made knobs a bit darker.
* Fluencerator: Random melody sequencer that use some rules from classical music theory to make it sound pleasant to the ear.
* Rebel: A note to chord expander. A rebellion against diatonic chords.

2.0.0
* Plugin released as open-source.
* Plugin made compatible with Rack 2.0.0
* Select ports have had tooltips added.
* Some modules now support bypass option.
* Lights have had added tooltips.
* Bass module now has context menu option to enable x4 oversampling.
* Bass module filter sweep envelope now goes 31% of ENVMOD below the cutoff setting if allowed to decay long enough.
* Bass module filter cutoff envelope now stacks even higher when fast accented notes in succession is played.
* Bass module has had reworked amplifier envelope for accented notes.
* Deprecated the Vxy module.

1.0.0
* Plugin made compatible with Rack 1.1.1
* Amp module now support polyphonic cables.
* Added custom units and scaling to context menu on many knobs.

0.6.12
* Aura: Removed from plugin.
* Flora: Removed passband gain compensation.
* Flora: Added option to select x4 oversample in context menu. (as x2 can at high resonance with high cutoff produce some alias)
* Flora: Adjusted the resonance power to be more equal across cutoff frequencies.
* Flora: Increased amount of drive the drive knob can turn to.
* Flora: Added auto-level option in context menu. Can compensate out gain for low or high drive settings.
* Bass: Resonance knob can now be turned up to more power.
* Some internal changes to some module algorithms.
* Modules graphics text is now capitalized.

0.6.11
* Zod: Added sidechain inputs.
* Zod: Added VU meters.
* Small graphical changes to knobs and ports.

0.6.10
* Mera: Added CV input
* Zod: Added dynamic range manipulator module.

0.6.9
* Rack minimum version 0.6.2b now required for several modules.
* Increased knob and CV octave ranges on the oscillators. (shouldn't affect old patches)
* Bass: Many changes to volume and filter envelopes of accented notes. (will affect sound of patches that uses accent, but hopefully to the better)
* Rails: Removed from plugin. (Can easily be replaced by any delay module)
* Switched all upsampling and decimation to Rack DSP API.
* Better anti-aliasing on some of the modules.

0.6.8
* Flora: Higher pole decimation filters.
* Flora: Passband gain compensation amount selectable via context menu.
* Flora: Better protection against non finite numbers.

0.6.7
* Flora: Protection against edge case of non-finite output.

0.6.6
* Flora: Fixed that the anti-aliasing was broken.

0.6.5
* Bass: Moved the gate/trig button.
* Vibrato: Added CV inputs for flanger and frequency.
* Flora: Made cutoff CV be 1V/Oct.
* Flora: Made cutoff knob be logarithmic.
* Flora: Replaced linearity with drive knob and CV.
* Bass: Made a filter adjustment.

0.6.4b
* Made a darker color scheme for the modules.

0.6.4
* Added Conv module.
* Added Digi module.
* Added Deadband module.

0.6.3
* Added 2 missing screws in Vibrato module.
* In Bass module accented notes filter sweep now has faster attack to make fast notes sound better. Slow notes will sound slightly less wauwy, but the tradeoff had to be made.
* Increased max value for resonance knob in Bass module.
* Many filter sweep envelope and volume envelope changes in Bass module.
* Added button to Bass that can switch input from gate to trigger.
* Added red light on Bass that will indicate oscillator gain is stressing the filter and might be soft clipped too much.
* Added Vxy module.

0.6.2
* Saw and Square module now morph between wave forms at lower frequencies than before.
* Made Flora and Bass passband gain not decrease too much when turning up resonance.
* Made some minor adjustments to accented envelopes in Bass module.
* Decreased MOD ENV range from 0-7500 to 0-4500 in Bass module.
* Increased VCA envelope decay in Bass module.
* Added Vibrato module.
* Added Mera module.
* Fixed missing screws on all panels.

0.6.1
* Made the Rails delay lower.

0.6.0
* Ported Autinn modules to Rack v0.6. (consider this a beta build for now)

0.5.21
* Autodafe compiled a mac binary, thank you!
* Fixed in Bass that accented notes were not attack softened when resonance was high.
* Increased the softening of accented notes at high resonance in Bass.
* Slightly increased range of cutoff knob in Bass.
* Changed the Bass filter to be pure 24dB.
* Added CV inputs to Bass module. So the module is a bit wider now.
* Removed description from Rack plugin module list. And sorted the list.
* Renamed Retri to Flora.
* Added Saw and Square oscillator modules.
* Removed sustain from Bass.
* Made Bass VCA envelope have linear attack, as its a declicker only anyway.
* Removed saturation at output, too expensive.
* Some more envelope changes to Bass.
* Removed clicky retrigger in Bass vca envelope.
* Made increased env mod decrease amount of extra pitch on accented notes in Bass.
* Declicked vca from filter envelope also.

0.5.1.20
* Added a bass synth

0.5.1.19
* Jette shape now works with randomize context menu.
* Flopper aliasing is now damped at lower sampling rates. I need to use better algorithm for anti-aliasing it, but won't be this release.
* Retri cutoff upper range limited, it did not behave well at the max positions anyway.
* Default position of linearity knob in Retri increased a bit to better match standard +-5V PP input.
* Upsampling in Retri is now better algorithm.
* Added DC, an AC to DC module.
* Removed high frequency DC offset (for real this time) from Oxcart by improving anti-aliasing. This also fixed amplitude changing with pitch.
* Made all oscillator lights blink speed dependent on frequency.
* Decreased the voltage of Oxcart to better conform with VCV standards.

0.5.1.18
* Updated graphics some more.
* Renamed Retri drive to linearity, is more accurate.

0.5.1.17
* Removed temperature knob and light from Retri. And rearranged knobs. Due to the way Rack indexes ports/knobs, this will probably mess up any patches with Retri, and it will have to be tuned/replugged again.
* Removed DC offset from Oxcart, except for a very tiny part.
* Made Jette anti-aliasing a little faster.
* Added Sjip oscillator. A little softer on the ears than a sine wave, IMO.
* Made initialize work on shape in Jette.
* Updated graphics a little.

0.5.1.16
* Removed the knob from Rails.
* Set default freq on Oxcart to be C instead of A. If this change will mess up your patch and it really matters to you, please complain in issues and I might change it back.
* Added Jette Oscillator module.
* Added Aura, another mono to stereo module.
* Added some color to the knobs.

0.5.1.15
* Optimized some code.

0.5.1.14
* Compiled binaries for Linux also.
* Small graphical change.

0.5.1.12
* Added knob to Rails.

0.5.1.11
* Added Rails mono to stereo module.

0.5.1.10
* The Retri cutoff frequency is now constantly auto-tuned to match desired cutoff as a function of sampling rate.
* The Retri resonance power is now autotuned to be approx constant (for resonance setting of less than 2/3) until higher frequencies.
* Retri can now self-oscillate at very high resonance setting.
* CPU consumption of Retri is now significant higher. Good sound costs..

0.5.1.9
* Changed graphics to make color less look like wires.
* Added Amp module.

0.5.1.8
* Realigned all graphics and added some color to the backgrounds.

0.5.1.7
* Fixed a bug in the Retri output algorithm.
* Added drive knob to Retri.
* Increased temperature range on Retri.

0.5.1.6
* Added Flopper.

0.5.1.5
* Added Dirt.

0.5.1.4
* Removed voltage knobs from Retri to avoid output being too attenuated.
* Reduced max resonance in Retri to 75% of what it was before.

0.5.1.3
* Anti-aliased the oscillator.

0.5.1.2
* Added a Oxcart oscillator.

0.5.1.1 
* Fixed filter saturation light.
* Introduced half step delay, to help on phase shifting.
* Added fine control knob of voltage.

0.5.1.0
* Made Retri filter.