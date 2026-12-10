# ScribePair

**An AI call secretary for Android.** ScribePair records your calls, writes them down, and pulls out what was agreed: tasks, meetings, purchases, amounts. Every item links to the minute of the call where it was said, so one tap plays it back.

*Formerly **CallPair**: the same app, renamed in December 2026.*

Website: **https://scribepair.net** · Download: [latest release](../../releases/latest)

[![ScribePair: the whole app in 100 seconds (YouTube)](https://scribepair.net/assets/video-en.jpg)](https://youtu.be/1MTIPZezxfs)

*The whole app in 100 seconds: [watch on YouTube](https://youtu.be/1MTIPZezxfs).*

<p>
<img src="screenshots/1-today.jpg" width="160" alt="Today: the day's briefing">
<img src="screenshots/2-call.jpg" width="160" alt="A call: what was agreed">
<img src="screenshots/3-transcript.jpg" width="160" alt="Transcript split by speaker">
<img src="screenshots/4-todo.jpg" width="160" alt="To do: tasks, purchases, meetings">
<img src="screenshots/5-ask.jpg" width="160" alt="Questions about your calls">
<img src="screenshots/6-answering-machine.jpg" width="160" alt="The AI answering machine on a call">
</p>

## What it does

- **Records calls**: regular phone calls and Telegram, WhatsApp and Viber calls, both voices (messengers from Android 14). No buttons to press during a call; a small chip shows that recording is on.
- **Transcribes** each call line by line: who said what.
- **Sums up** the call and makes a list of tasks, meetings and purchases with dates. Meetings can go to your calendar.
- **Search and questions**: search every call by words, names and numbers, or ask in plain words ("What did Andrew say about the price, and when?"). The answer shows the call and plays the exact moment.
- **Voice chat** with the AI about your calls.
- **AI answering machine**: answers on your own number, without call forwarding, by your instructions; it says it is an assistant and that the call is recorded. You can take the call over with one tap.
- **Voice messages** from messengers and voice recorder files can be transcribed too.
- **Your own AI keys** if you like: OpenAI, Gemini, Claude, Groq or any OpenAI-compatible service, chosen per job.
- Every recording can also go to a folder on the phone, sorted by year and month, with its transcript beside it.
- 11 languages; light, dark and Glass looks.

## How it records

Android doesn't give ordinary apps the other person's voice. ScribePair connects to the phone once through **Wireless debugging** (pairing by a six-digit code, right on the phone) and starts its own recording service with shell rights. **No root, no Shizuku.** On phones without Wireless debugging (some Huawei), recording is started from a computer over USB with one button on [scribepair.net/usb](https://scribepair.net/usb). If your phone records calls itself (Samsung, Xiaomi with the stock dialer), ScribePair can simply take its recordings.

The app walks you through setup step by step; it takes a couple of minutes.

## What's free

Free with no limits: recording, playback and search, and Russian transcription on the phone itself. You can try the rest once: 5 calls or 20 minutes of transcription and AI, 3 questions to the AI and one AI answering machine call. After that, cloud transcription, AI summaries, questions and the AI answering machine come with a subscription, or with your own AI key (you pay that service directly; Groq has a free plan with daily limits). No ads.

## Your data

Recordings, transcripts and summaries stay on your phone. For cloud transcription the audio goes through our server in Germany to the speech service and is deleted right away; for summaries the AI gets the call's text with the contact's name, without the phone number. Both can be turned off. With your own key, requests go from the phone straight to the service you chose. Details: [privacy policy](https://scribepair.net/privacy/).

Record only your own calls on your own phone. In some countries you need the other person's consent; telling them is up to you.

## Requirements

- Android 11 or newer, arm64-v8a
- Package name: `app.callpair`
- Tested on Redmi Note 14 (HyperOS 3, Android 16). Reports from other phones are welcome: open an [issue](../../issues) with your model, Android version and whether both voices were recorded.

## Download and updates

Get the APK from the [latest release](../../releases/latest) or from [scribepair.net](https://scribepair.net). After installing, the app updates itself.

SHA-256 of the signing certificate:
`38504c58b8fbbd1d349aff67187a9e60385fc38f1a937619c88bca6b91fca686`

The source code is not public; this repository holds releases and this page.
