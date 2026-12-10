---
title: "Pedestrian Signal!"
thumbnail: /assets/images/blogs/pedestrian_signal_1/cover.png   # optional: small image in the list
thumbnail_width: 225px      # optional: override the thumbnail size for this post
thumbnail_height: 180px

gallery_downed_signal:
  - image_path: https://res.cloudinary.com/uzoen9fy/image/upload/v1796865938/IMG_4660.heic
    url: https://res.cloudinary.com/uzoen9fy/image/upload/v1796865938/IMG_4660.heic
    title: "this has got to be the funniest cone placement ive seen"
  - image_path: https://res.cloudinary.com/uzoen9fy/image/upload/v1796865939/IMG_4674.heic
    url: https://res.cloudinary.com/uzoen9fy/image/upload/v1796865939/IMG_4674.heic
  - image_path: https://res.cloudinary.com/uzoen9fy/image/upload/v1796865940/IMG_4688.heic
    url: https://res.cloudinary.com/uzoen9fy/image/upload/v1796865940/IMG_4688.heic
  - image_path: https://res.cloudinary.com/uzoen9fy/image/upload/v1796865939/IMG_4683.heic
    url: https://res.cloudinary.com/uzoen9fy/image/upload/v1796865939/IMG_4683.heic

gallery_initial_get:
  - image_path: https://res.cloudinary.com/uzoen9fy/image/upload/v1796865326/IMG_8606.jpg
    url: https://res.cloudinary.com/uzoen9fy/image/upload/v1796865326/IMG_8606.jpg
  - image_path: https://res.cloudinary.com/uzoen9fy/image/upload/v1796865325/IMG_8493.heic
    url: https://res.cloudinary.com/uzoen9fy/image/upload/v1796865325/IMG_8493.heic
    title: "hand for scale"
  - image_path: https://res.cloudinary.com/uzoen9fy/image/upload/v1796866405/Screenshot_2026-12-09_203148.png
    url: https://res.cloudinary.com/uzoen9fy/image/upload/v1796866405/Screenshot_2026-12-09_203148.png
    title: "model"
  - image_path: https://res.cloudinary.com/uzoen9fy/image/upload/v1796865323/IMG_8176.heic
    url: https://res.cloudinary.com/uzoen9fy/image/upload/v1796865323/IMG_8176.heic
    title: "in my room"

gallery_backside:
  - image_path: https://res.cloudinary.com/uzoen9fy/image/upload/v1796865323/IMG_8506.heic
    url: https://res.cloudinary.com/uzoen9fy/image/upload/v1796865323/IMG_8506.heic

gallery_build:
  - image_path: https://res.cloudinary.com/uzoen9fy/image/upload/v1796865321/IMG_8471.heic
    url: https://res.cloudinary.com/uzoen9fy/image/upload/v1796865321/IMG_8471.heic
  - image_path: https://res.cloudinary.com/uzoen9fy/image/upload/v1796865325/IMG_8473.heic
    url: https://res.cloudinary.com/uzoen9fy/image/upload/v1796865325/IMG_8473.heic
  - image_path: https://res.cloudinary.com/uzoen9fy/image/upload/v1796865324/IMG_8462.heic
    url: https://res.cloudinary.com/uzoen9fy/image/upload/v1796865324/IMG_8462.heic
  - image_path: https://res.cloudinary.com/uzoen9fy/image/upload/v1796865322/IMG_8570.heic
    url: https://res.cloudinary.com/uzoen9fy/image/upload/v1796865322/IMG_8570.heic

gallery_room:
  - image_path: https://res.cloudinary.com/uzoen9fy/image/upload/v1796875295/IMG_8613.heic
    url: https://res.cloudinary.com/uzoen9fy/image/upload/v1796875295/IMG_8613.heic
  - video: IMG_8609
  - image_path: https://res.cloudinary.com/uzoen9fy/image/upload/v1796865326/IMG_8578.heic
    url: https://res.cloudinary.com/uzoen9fy/image/upload/v1796865326/IMG_8578.heic
    title: "it's ridiculously bright lol"
---

~tldr~ pedestrian signal setup in room it might be my favorite thing ever

<div class="media-row" style="--shift: -1vw;">
  {% include loop_video.html id="IMG_8579" width=600 size="500px"%}
</div>


## Intro
I've been fascinated with road signals for a good while now, but out of all of them, the pedestrian crossing signal has to be my favorite. It was an absolute dream of mine to own one of them, but the opportinities for a civilian to acquire these are few and far between. I have come close, though - over this summer, a few friends and I were walking down Mass Ave when we saw a downed pedestrian sign that was still operating. 

{% include gallery id="gallery_downed_signal" class="gallery-equal" height="300px"%}

Ngl thinking back, it had exposed 120VAC just out in the street, on an object that many people would probably be curious about. Oh, how much I wanted to take it...but we would never, ever do such a thing...surely. The signal was still downed for a few more days until it was removed and replaced with a new signal.

About a week later, I emailed Cambridge DoT (who forwarded me over to Mass DCR) about the replaced signal, and the possibility of taking the old one off of their hands. To my surprise, I got a response after just a few days! But after several more follow-ups, I was left ghosted by DCR, who probably have more important priorities than giving an old traffic signal to some random student in Cambridge.

<figure style="max-width: 500px; margin: 2em auto;">
  <img src="https://res.cloudinary.com/uzoen9fy/image/upload/v1796865739/Screenshot_2026-12-09_202137.png" alt="dcr email">
</figure>

Anyway, I kept this desire to own one of these on the backburner for several months, until I came upon this listing on Facebook Marketplace™ my beloved. I genuinely felt like the stars aligned with a listing of just $40 (MSRP $300), a model that was quite good-looking (incandescent-look🤩 vs dot-matrix😐), and being not far from Cambridge. So I bought it.

My first impression was just how large it was. These things are usually mounted high up, so our sense of scale is distorted. Holding one in your hands really lets you get a feel for the size.

The model is a GE [PS7-CFF1-VLA](https://cdn.currentlighting.com/site/specsheet/TRAF289-GTX-City-PS7-CFF1-VLA-Pedestrian-Signal-Spec-Sheet.pdf){:target="_blank" rel="noopener noreferrer"}.

{% include gallery id="gallery_initial_get" class="gallery-equal" height="300px"%}

## Module and Build
The module itself has 3 wires that a dedicated traffic signal controller would hook up to:
- WALK (H)
- COM (N)
- STOP (H)

COM would always be connected to neutral, and the controller would switch between connecting hot/live to the WALK wire (light up the walking man) and the STOP wire (light up the red hand).

<figure style="max-width: 500px; margin: 2em auto;">
  <img src="https://res.cloudinary.com/uzoen9fy/image/upload/f_auto,q_auto,w_600/v1796865324/IMG_8463.heic" alt="backside">
</figure>

What was really fascinating was how the countdown was controlled. I had expected some signal pins on the module to control the 7-segment displays, but all the timing was done internally. Each cycle consists of:
- Walk for `x` seconds
- Flash hand and countdown for `y` seconds
- Solid hand for `z` seconds

On the first cycle after power-up, the controller would run the cycle (switching the AC lines) for however long it's programmed to. The module would **time the hand flashing cycle** and on the next cycle, start the countdown for however long the previous cycle was! So the countdown doesn't display until the second cycle, and is regluated by nothing except the module's internal timing!

After cleaning it off, I put together a DIY controller with an ESP32 and some relays. This [Reddit post](https://www.reddit.com/r/computers/comments/p30yxv/ive_come_into_ownership_of_this_pedestrian/){:target="_blank" rel="noopener noreferrer"} was helpful in getting started. I'm quite happy with how it turned out:

{% include gallery id="gallery_backside" class="gallery-equal" height="500px"%}

{% include gallery id="gallery_build" class="gallery-equal" height="300px"%}


Powering it on for the first time:

<figure style="max-width: 700px; margin: 2em auto;">
  <video controls preload="metadata" playsinline
         poster="https://res.cloudinary.com/uzoen9fy/video/upload/v1796865326/IMG_8500.jpg"
         style="width: 100%; border-radius: 8px;">
    <source src="https://res.cloudinary.com/uzoen9fy/video/upload/v1796865326/IMG_8500.mov" type="video/webm">
    <source src="https://res.cloudinary.com/uzoen9fy/video/upload/v1796865326/IMG_8500.mov" type="video/mp4">
  </video>
</figure>


When my roommate [Evan](https://www.mit.edu/~limevan/){:target="_blank" rel="noopener noreferrer"} and I built our lofts at the beginning of the year, we added ceiling joists just to hang decor like this. It's now on a looping crosswalk cycle hanging in our room:

{% include gallery id="gallery_room" class="gallery-equal" height="300px"%}

## Next Steps

I really love this thing, but the mechanical relays during the countdown are so loud. I'm thinking of switching to solid-state relays.

Also, the fact that I own this and am only running a standard crosswalk cycle feels wasteful. In addition, why have 7-segment displays if you're limited to an internally regulated countdown? I want to:
- Disassemble the module itself to see how it works. I'm curious as to their design for lighting the walking man/stop hand on the same region.
- See if I can have control over 7-segment display to make patterns, letters, etc.

If/when I do that, that will be a separate blog.

Yay!