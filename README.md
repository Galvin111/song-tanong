# Song Tanong

A Pinoy party quiz for two to four teams, played in the browser.

Teams take turns picking a gift. Each gift is a category: **Song Tanong** or **General Knowledge**. After a song question, the exact part of the song plays from YouTube so everyone can hear if the answer was right. A 30-second lightning round breaks ties.

The host can change the questions and answers under **Setup**. Changes stay in that browser only.

It is one file, `index.html`, with no build step. To run it on your own computer, use `python3 -m http.server` in this folder and open `http://localhost:8000`. YouTube clips do not play when the file is opened directly.
