# Song Tanong

A Pinoy party quiz with buzzers, for two to four teams, played in the browser.

Play it: https://galvin111.github.io/song-tanong/

Pick a gift to get a question from its category: **Song Tanong** or **General Knowledge**. The first team to buzz answers first. After a song question, the exact part of the song plays from YouTube so everyone can hear if the answer was right. A 60-second lightning round on the buzzers breaks ties.

**Buzzers:** two teams use the A and L keys, three use A, G and L, four use A, F, J and L. On a touch screen, tap the big buttons.

The host can change the questions and answers under **Setup**. Changes stay in that browser only.

It is one file, `index.html`, with no build step. To run it on your own computer, use `python3 -m http.server` in this folder and open `http://localhost:8000`. YouTube clips do not play when the file is opened directly.
