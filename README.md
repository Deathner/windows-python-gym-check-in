# Gym Membership Face Check-In using FaceOnLive SDK Windows Python

Let members enter gyms and clubs with a face scan instead of a card or fob.

Start here if you need gym membership face check-in in a Windows (Python) app. It wires the FaceOnLive SDK into a simple capture flow you can extend.

## What you need

- Python 3
- Windows 10 or Windows 11
- The FaceOnLive Windows liveness package

## Where this fits

Member check-in should take about a second. A single capture with an immediate answer works best, and the membership lookup should be cached so the turnstile does not wait on the network.

## What's inside

```
windows-python-gym-check-in/
├── README.md
├── .gitignore
├── app.py
├── requirements.txt
├── frontend/index.html
├── frontend/styles.css
└── frontend/app.js
```

## Key features

- Contactless member check-in at turnstiles
- Membership lookup by face match
- Liveness to prevent sharing of membership photos
- Built on the [FaceOnLive SDK](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Windows), written in Python
- Includes a browser capture page in `frontend/` and a backend in Python

## Getting started

1. Download the SDK files from [Face-Liveness-Detection-SDK-Windows releases](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Windows/releases).
2. Request a license key from [FaceOnLive](https://solutions.faceonlive.si) and keep it out of source control.
3. Add the SDK following the integration guide in [Face-Liveness-Detection-SDK-Windows](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Windows).
4. Start the on-premise SDK service on port 8093, activate it with your license, then start this backend and open `frontend/index.html` in a browser.

Tip: Create a virtual environment so the SDK dependencies stay isolated from other projects.

## Security and privacy

- Never commit license keys, secrets or customer images.
- Test liveness and matching with consented test data only.

## See also

- [Face Recognition SDK](https://solutions.faceonlive.si)
- [Face Liveness Detection SDK](https://solutions.faceonlive.si)
- [ID Card and Passport Recognition SDK](https://solutions.faceonlive.si)

Personal test project for the FaceOnLive SDK. The SDK itself is documented in [Face-Liveness-Detection-SDK-Windows](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Windows).
