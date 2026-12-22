# PassGuard – Smart Password Strength Checker

PassGuard is a web application that checks how strong a password is, explains what is wrong with it in plain language, and can generate a strong random password. It was built as a Cyber Security Awareness project.

> **Privacy:** all analysis runs locally in your browser. Passwords are never stored, sent to a server, or logged.

## Features

- **Live strength meter:** five levels (Very Weak, Weak, Medium, Strong, Very Strong) with colour and percentage, updated while you type
- **Security checklist:** 11 checks with a green tick or a red/orange cross
- **Pattern detection:** repeated characters, sequences (`12345`, `abcde`), keyboard patterns (`qwerty`), common passwords and words, possible birth years
- **Improvement suggestions:** beginner-friendly tips for every missing requirement
- **Before and after comparison:** your password's level, score and missing items next to a random example password
- **Final security report:** strength, length, character mix, weaknesses, recommendations and final status
- **Crack-time estimate:** an approximation only (assumes 10 billion guesses per second)
- **Password generator:** 16 to 32 characters with uppercase, lowercase, numbers and symbols, using `crypto.getRandomValues()`
- **Controls:** Show/Hide, Copy, Reset, and sample passwords for all five levels

## How the score works

The score is not just a character count. PassGuard estimates entropy (length × variety of character types), then lowers the score for predictable patterns such as repeats, sequences, keyboard patterns, common words and years. Common passwords are capped at a very low score, passwords under 8 characters cannot go above Weak, and Very Strong needs at least 12 characters.

| Level | Score |
|---|---|
| Very Weak | 0–19 |
| Weak | 20–39 |
| Medium | 40–59 |
| Strong | 60–79 |
| Very Strong | 80–100 |

## Technology

HTML5, CSS3, JavaScript (no libraries or frameworks) and the Web Crypto API.

## Run it

No installation needed. Download or clone the repository and open `index.html` in any modern browser.

```bash
git clone https://github.com/<your-username>/PassGuard.git
cd PassGuard
# then open index.html in your browser
```

## Publish it online (GitHub Pages)

1. Open the repository on GitHub, then **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, select the `main` branch and the `/ (root)` folder, then click **Save**.
3. After a minute, your site is live at `https://<your-username>.github.io/PassGuard/`.

## Screenshots

| | |
|---|---|
| ![Homepage](screenshots/01-homepage.png) | ![Weak password](screenshots/02-weak-password.png) |
| ![Strong password](screenshots/03-strong-password.png) | ![Generator and comparison](screenshots/04-generator-before-after.png) |

![Security report](screenshots/05-security-report.png)

## Disclaimer

PassGuard is an educational tool. The strength score and crack-time estimate are approximations, and no password is completely unhackable. Use a different password for every account and turn on two-factor authentication.

## Future scope

- Check passwords against known breaches with a privacy-preserving (k-anonymity) lookup
- Larger dictionary and better pattern detection
- Passphrase generator, Hindi and Marathi support
- Browser extension and mobile app
