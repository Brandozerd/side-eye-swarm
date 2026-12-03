# side-eye swarm 😒

ok so this is a supa dupa cool swarm of like 3000 glowing particles that you control with
your hands. just your webcam, nothing else. no extra hardware, it all runs in the browser,
and your video never leaves your computer (i'm not tryna spy on anyone lol)

**try it here:** https://brandozerd.github.io/side-eye-swarm/handswarm.html
(use chrome if you can, and yes you have to allow the camera, i promise it's chill)

![hand mirror](images/mirror.gif)

## what it does

there's 5 modes, just press the number keys:

1. **cloud**: the swarm follows your finger around like a little pet
2. **condensed**: it all squishes into one tiny ball
3. **word**: type literally anything and the particles spell it out
4. **hand mirror**: the particles turn into a copy of your hands. this one is supa dupa
   satisfying and honestly my favorite
5. **asl**: hold up an asl letter and the swarm spells what you're signing

you can also do stuff with your hands:
- pinch to squish the swarm, or in mirror mode it BLOWS UP your particle hand 💥
- make a fist to squeeze it, open your hand to let it spread out
- hold a thumbs up to switch modes
- in mirror mode with both hands up, point with one hand and the particles slowly flow over
  to the other one. it looks like a little river and i stared at it way too long

press `L` to switch between split screen, swarm only, and webcam only.

![split screen](images/split.png)

## why i made it

i watched big hero 6 and the microbots were sooo sick. i kept thinking "could i make that
with just my laptop?" so here we are. eventually i want to control it with my EYES, which is
why it's called side-eye swarm lol

## how i made it

just html and javascript, no fancy frameworks. the particles are drawn on an html canvas and
the hand tracking is google's [mediapipe](https://developers.google.com/mediapipe), which finds
21 points on each of your hands. kinda wild that it works in a browser tbh

every particle basically just gets pulled toward a target, with some friction so it doesn't
go crazy and a speed limit. each mode just changes what the target is. for hand mirror, every
particle gets stuck to one "bone" of your hand (like the part between two knuckles) and a random
spot along it, and that's how it makes the hand shape.

for asl, it turns your hand into 63 numbers and compares them to letters i recorded myself
using k-nearest neighbors. basically it finds the 5 hands that look the most like yours and
they vote on what letter it is. democracy but for hands

## stuff that broke (a lot)

- the whole screen turned cyan and i was so confused. turns out i spelled `fillStyle` as
  `fillStiyle` and javascript just... doesn't tell you. thanks javascript
- safari got stuck on "asking for camera" FOREVER because it won't play a video that's hidden
  with `display:none`. took me way too long to figure that one out
- pinching kept flickering on and off super fast, so i added smoothing and made the pinch
  start and stop at different distances so it stops freaking out
- mirror mode crashed because i used a variable before the line that made it. order matters
  in javascript, who knew

## run it yourself

you just need python and a webcam, that's it.

```sh
git clone https://github.com/Brandozerd/side-eye-swarm && cd side-eye-swarm
python -m http.server 8000
```

then go to `http://localhost:8000/handswarm.html` and allow the camera. boom, done.

for asl mode, open `asl.html` first, hold up a letter and press that key a bunch of times to
record it (like 30 times), then go back to `handswarm.html` and press 5.

## what's next

- eye tracking (the actual "side-eye" part!!)
- a supa dupa cool 3d hologram mode
- testing the asl part on other people's hands to see if it actually works for them and
  not just me

## ai use

i used claude a lot for math ngl. it explained stuff to me (vectors, smoothing, knn), helped me
find a TON of bugs.
## credits

hand tracking by [mediapipe](https://developers.google.com/mediapipe). inspired by big hero 6,
not affiliated with disney obviously 😭
