# Fermata

*Conduct a virtual orchestra with your bare hands.*

Fermata puts you on the podium of a 3D concert hall. Your webcam tracks your hands, and the orchestra follows them. Raise your right hand and the musicians lift their instruments. Bring it down and the music begins. Beat faster and they play faster. Point at the strings and they swell. Close your fist and the hall falls silent.

When the last note fades, the audience decides how you did.

> **Status:** early development. Nothing playable yet.

## Gestures (planned)

| Gesture | Effect |
| --- | --- |
| Raise your right hand and hold | Orchestra gets ready |
| Downbeat | Music starts |
| Speed of your beat | Tempo |
| Height of your hand | Dynamics, from *piano* to *forte* |
| Point with your left hand | Brings that section forward |
| Close your fist | Cut-off |

## Built with

- [Three.js](https://threejs.org/) for the concert hall
- [MediaPipe Hand Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker) for hand tracking
- Web Audio + MIDI for the orchestra

Everything runs in the browser. No install, no headset, just a webcam.

## License

[MIT](LICENSE)
