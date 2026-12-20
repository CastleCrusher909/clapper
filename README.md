# Clap-controlled lamps

Two little browser projects built on a [Teachable Machine](https://teachablemachine.withgoogle.com/) audio model that recognizes **claps** and a **rolling R**.

## Clapper (`clapper.html`)
Clap to switch real lamps on and off. The page listens through your mic, and when it hears a clap it triggers an Alexa routine through [Voice Monkey](https://voicemonkey.io), which switches an Alexa smart plug.

Setup:
1. In Voice Monkey, create a Routine Trigger. In the Alexa app, make a routine that runs when it fires and toggles your plug.
2. Open `clapper.html` in Chrome, open **Settings**, and enter your Voice Monkey API token and trigger ID.
   They're saved in your browser only. Alternatively, copy `config.example.js` to `config.js` and fill it in (`config.js` is git-ignored).
3. Click **Start mic** and clap.

There's a cooldown (2 s by default) so one clap doesn't flicker the lamps. Without a token, the page runs in demo mode and only the on-screen bulb changes.

## Clap & Roll (`clap-and-roll.html`)
A tiny driving game: roll your R to drive and clap to jump over cones. With no mic, hold → to drive and press Space to jump.

## Running locally
The mic needs a secure page, so serve the folder rather than opening the file directly:

```bash
python3 -m http.server 8765
```

Then open http://localhost:8765/clapper.html.

Built with TensorFlow.js and `@tensorflow-models/speech-commands`.
