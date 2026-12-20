# 🎄 Christmas Jeopardy

A festive, browser-based Jeopardy-style trivia game for Christmas parties, family gatherings, and holiday game nights. **Contestants see the game board on a smart TV while the host keeps the answer key open on a phone.**

## 🎅 How the two-screen setup works

| Screen | File | Who uses it |
| --- | --- | --- |
| 📺 Smart TV (or computer connected to TV) | `christmas-jeopardy.html` | Contestants watch the board, clues, and scores. |
| 📱 Host's phone | `christmas-jeopardy-host-key.html` | Host privately looks up answers by round, category, and dollar value. |

**Important:** These are two independent pages. The phone answer key does **not** control or synchronize with the TV game. Use the TV browser, a mouse, or a connected computer to select clues, reveal answers, and award points.

## 🚀 Quick start

1. Open `# 🎄 Christmas Jeopardy

A festive, browser-based Jeopardy-style trivia game for Christmas parties, family gatherings, and holiday game nights. **Contestants see the game board on a smart TV while the host keeps the answer key open on a phone.**

## 🎅 How the two-screen setup works

| Screen | File | Who uses it |
| --- | --- | --- |
| 📺 Smart TV (or computer connected to TV) | `christmas-jeopardy.html` | Contestants watch the board, clues, and scores. |
| 📱 Host's phone | `christmas-jeopardy-host-key.html` | Host privately looks up answers by round, category, and dollar value. |

**Important:** These are two independent pages. The phone answer key does **not** control or synchronize with the TV game. Use the TV browser, a mouse, or a connected computer to select clues, reveal answers, and award points.

## 🚀 Quick start

1. Open `christmas-jeopardy.html` in a browser on your smart TV, or open it on a laptop and connect the laptop to your TV with HDMI or screen casting.
2. Open `christmas-jeopardy-host-key.html` on the host's phone.
3. Keep the phone screen private so contestants cannot see the answers.
4. On the game screen, rename teams if desired and use **Add team** or **Remove last team** (2–6 teams).
5. Select a category and dollar-value tile to display a clue. Read it aloud and let teams answer.
6. Check the phone's answer key using the same **round, category, and dollar value**.
7. Use **Show answer** on the TV when ready, then use the **+** or **−** buttons to update team scores. Select **Back to board** to continue.
8. Use **Next round** to move to Double Jeopardy, then Final Jeopardy. At the end, use **Crown the winner**.

> **Host tip:** The TV game itself contains a **Show answer** button. Wait until everyone has answered before pressing it.

## 🌐 Publish with GitHub Pages

1. Create a GitHub repository and upload both HTML files, keeping their filenames unchanged.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select your main branch and **/(root)**, then save.
4. Once GitHub Pages is live, open these URLs (replace `USERNAME` and `REPOSITORY`):

   - **TV game:** `https://beeswarm25.github.io/christmas-jeopardy/christmas-jeopardy.html`
   - **Phone answer key:** `https://beeswarm25.github.io/christmas-jeopardy/christmas-jeopardy-host-key.html`

5. Bookmark the game on your TV device and the answer key on your phone.

**Privacy warning:** A GitHub Pages site is publicly accessible. Anyone with the answer-key URL, or access to the published repository, can read the answers. Keeping the page off the TV does not make it secret. If surprise matters, share the answer key only with the host and consider keeping it off the public site.

## 🎯 Game features

- **Jeopardy:** 5 categories × 5 clues, worth $100–$500.
- **Double Jeopardy:** 5 new categories × 5 clues, worth $200–$1,000.
- **Daily Doubles:** 1 randomly placed in Jeopardy and 2 in Double Jeopardy, with team-specific wagers.
- **Final Jeopardy:** A final clue with wagers for teams that have a positive score.
- **Team scoring:** Start with 3 teams; support 2–6, editable names, and positive or negative scores.
- **Mobile host key:** Answers grouped by round and category, with clue text for easy matching.
- **Festive styling:** Holiday colors and animated Christmas lights (with reduced-motion support).

## 🛠 Requirements and notes

- No installation, backend, or account required to open the HTML files locally.
- A modern browser is recommended. The game loads Google Fonts when internet access is available; fallback fonts are provided.
- The TV game and phone key do not share state, scores, or clue progress.
- **New game** resets the game and scores. Refreshing or closing the game page also loses the current session; there is no save/resume feature.
- For the best TV experience, use a laptop connected by HDMI if the smart TV browser is difficult to navigate. Full-screen browser mode may help.

## 📁 Repository files

```text
christmas-jeopardy.html           # Main game board for TV
christmas-jeopardy-host-key.html  # Private host reference for phone
README.md                         # Setup and gameplay instructions
```

## 🎁 Hosting tips

- Test both pages before guests arrive.
- Keep the host's phone out of view of the contestants.
- Have one person operate the game board and update scores.
- Choose whether to accept close variations of an answer before play begins.

**Merry Christmas and happy playing!** 🎄
` in a browser on your smart TV, or open it on a laptop and connect the laptop to your TV with HDMI or screen casting.
2. Open `christmas-jeopardy-host-key.html` on the host's phone.
3. Keep the phone screen private so contestants cannot see the answers.
4. On the game screen, rename teams if desired and use **Add team** or **Remove last team** (2–6 teams).
5. Select a category and dollar-value tile to display a clue. Read it aloud and let teams answer.
6. Check the phone's answer key using the same **round, category, and dollar value**.
7. Use **Show answer** on the TV when ready, then use the **+** or **−** buttons to update team scores. Select **Back to board** to continue.
8. Use **Next round** to move to Double Jeopardy, then Final Jeopardy. At the end, use **Crown the winner**.

> **Host tip:** The TV game itself contains a **Show answer** button. Wait until everyone has answered before pressing it.

## 🎯 Game features

- **Jeopardy:** 5 categories × 5 clues, worth $100–$500.
- **Double Jeopardy:** 5 new categories × 5 clues, worth $200–$1,000.
- **Daily Doubles:** 1 randomly placed in Jeopardy and 2 in Double Jeopardy, with team-specific wagers.
- **Final Jeopardy:** A final clue with wagers for teams that have a positive score.
- **Team scoring:** Start with 3 teams; support 2–6, editable names, and positive or negative scores.
- **Mobile host key:** Answers grouped by round and category, with clue text for easy matching.
- **Festive styling:** Holiday colors and animated Christmas lights (with reduced-motion support).

## 🛠 Requirements and notes

- No installation, backend, or account required to open the HTML files locally.
- A modern browser is recommended. The game loads Google Fonts when internet access is available; fallback fonts are provided.
- The TV game and phone key do not share state, scores, or clue progress.
- **New game** resets the game and scores. Refreshing or closing the game page also loses the current session; there is no save/resume feature.
- For the best TV experience, use a laptop connected by HDMI if the smart TV browser is difficult to navigate. Full-screen browser mode may help.

## 📁 Repository files

```text
christmas-jeopardy.html           # Main game board for TV
christmas-jeopardy-host-key.html  # Private host reference for phone
README.md                         # Setup and gameplay instructions
```

## 🎁 Hosting tips

- Test both pages before guests arrive.
- Keep the host's phone out of view of the contestants.
- Have one person operate the game board and update scores.
- Choose whether to accept close variations of an answer before play begins.

**Merry Christmas and happy playing!** 🎄
