# A psychoacoustic plugin can only be tested through its physical correlates

Status: open

The repository's tests compare a plugin's output with expected values from its spec. Perception cannot be measured that way, and a synth has no impulse response to compare. What can be tested are the physical correlates of the effect: partial frequencies, the spectral envelope, the frequency difference between left and right. The spec would have to state these as expected values with a tolerance, together with how they are measured, for example by rendering a note and analysing its spectrum.

## Links

- [A synth would leave the repository's current effect-only scope](202612200820-synth-leaves-effect-scope.md): the other open question for this repository
- [A Shepard-Risset generator is a good first candidate](202612200821-shepard-first-candidate.md): its correlates are fully specifiable
