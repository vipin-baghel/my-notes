# Day 12 · Voice and chatbot testing

[Previous day](../11_LangSmith/README.md) · [Next day](../13_CICD_&_Leadership/README.md) · [Practice workbook](Practice.md)

Follow a caller from keypad input to speech recognition, playback and a corrected order lookup. At each step, ask what the software recorded and what the caller actually experienced.

## Study order

| Lesson | Interview question | Practice |
|---|---|---|
| [1. IVR, keypad input and call routing](1_IVR_and_DTMF_Testing.md) | A caller pressed 0 and heard “Connecting you.” Did the transfer succeed? | [Lesson 1](Practice.md#lesson-1) |
| [2. Speech-to-text accuracy and critical details](2_Speech_to_Text_Testing.md) | Two transcripts each contain one wrong word. Do they have the same business impact? | [Lesson 2](Practice.md#lesson-2) |
| [3. Text-to-speech and audio delivery](3_Text_to_Speech_and_Audio_Testing.md) | The synthesis API succeeded. Why did the customer hear only half the reply? | [Lesson 3](Practice.md#lesson-3) |
| [4. Multi-turn conversations](4_Multi_Turn_Conversational_Testing.md) | The user corrects an order ID. What if the old lookup returns last? | [Lesson 4](Practice.md#lesson-4) |

## Terms to know

- **IVR**  Interactive voice response, the phone menu and routing logic.
- **DTMF**  Dual-tone multifrequency, the signaling used for keypad digits.
- **STT and TTS**  Speech to text recognizes what someone says. Text to speech turns a written reply into audio.
- **Barge-in**  The caller interrupts a prompt that is still playing.

## How to study

On your first pass, read through the sample interview answer. Predict the result of the short exercise before checking it. On the second pass, run the worked examples and explain one failure aloud.

The local Python examples use Python 3.10+ and synthetic data. Save the worked blocks under their suggested names in a practice folder. Keep files from the same lesson together for local imports. Replaying events can test the logic. Actual playback and intelligibility require audio observations.

## Final interview drill

The caller says “104, sorry, 105” while an old response is playing. Describe the expected final transcript, active order, outgoing lookup, cancellation and audible answer. Then decide which checks could run on a saved event list and which need actual audio.

[Previous day](../11_LangSmith/README.md) · [Next day](../13_CICD_&_Leadership/README.md)
