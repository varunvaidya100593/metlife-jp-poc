# MetLife Japan · Conversational AI POC: web test page

A static page that connects to the Kore.ai Agent Platform POC (project "Metlife ASEAN", dev deployment):

- **Chat**: Kore.ai Web SDK (headless `AgentSDK`) on web channel `MetLife JP Web (GitHub Pages, dev)`. The public key is origin-restricted to `https://varunvaidya100593.github.io` and `http://localhost:8080`.
- **🎙 Mic in the chat window**: Web SDK browser voice (`sdk.voice()`, realtime). Needs realtime voice to be configured for the deployment in Studio.
- **📞 Call**: click-to-call (WebRTC SIP → Kore VG) to the project's voice channel number (pipeline voice: STT → agent → TTS). Set the number in ⚙, or open the page with `?bot=+1XXXXXXXXXX`.

The Kore VG click-to-call libraries (`click2call.umd.js`, `ac_webrtc.min.js`) load from jsDelivr, pinned to an immutable commit of `dialog-axiata-demo`.

POC test page only. It is not a MetLife website. Use test data.
