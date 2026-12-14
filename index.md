---
title: ToonPix
---

# ToonPix

**ToonPix** is a free 2D animation app for Android, iPhone, and iPad. Draw frame by frame with your finger or stylus and bring your characters to life.

## Features

- **Frame-by-frame drawing** with brush and eraser, pressure support on compatible styluses.
- **Layers and timeline**: organize your animation, duplicate frames, adjust timing.
- **Onion skin** to see the previous and next frames while you draw.
- **Export** your animation as PNG sequence, animated GIF or MP4 video.
- **100% offline**: no account, no ads, no data collection. Your drawings never leave your device.

## Availability

- [Get ToonPix on Google Play](https://play.google.com/store/apps/details?id=com.copix.toonpix.app) (Android)
- [Get ToonPix on the App Store](https://apps.apple.com/us/app/toonpix-2d-animation/id6839240520) (iPhone and iPad)

## Privacy

ToonPix works fully offline and does not collect any personal data. Read the full
[Privacy Policy](PRIVACY_POLICY/).

## Contact

Questions, feedback or support? Send us a message — we read everything.

<form id="contact-form">
  <p>
    <label for="c-email">Your email (so we can reply)</label><br/>
    <input id="c-email" type="email" style="width: 95%" placeholder="you@example.com"/>
  </p>
  <p>
    <label for="c-subject">Subject</label><br/>
    <input id="c-subject" type="text" style="width: 95%" placeholder="Question about ToonPix"/>
  </p>
  <p>
    <label for="c-message">Message</label><br/>
    <textarea id="c-message" rows="6" style="width: 95%" placeholder="Tell us something…"></textarea>
  </p>
  <p>
    <button type="submit">Send message</button>
  </p>
</form>

<script>
document.getElementById('contact-form').addEventListener('submit', function (e) {
  e.preventDefault();
  var email = document.getElementById('c-email').value.trim();
  var subject = document.getElementById('c-subject').value.trim() || 'ToonPix contact';
  var message = document.getElementById('c-message').value.trim();
  if (!message) { alert('Please write a message first.'); return; }
  var body = message + (email ? '\n\n—\nReply to: ' + email : '');
  window.location.href = 'mailto:mguadagnini@gmail.com'
    + '?subject=' + encodeURIComponent(subject)
    + '&body=' + encodeURIComponent(body);
});
</script>

You can also write directly to <mguadagnini@gmail.com>.
