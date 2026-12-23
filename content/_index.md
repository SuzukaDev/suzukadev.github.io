---
title: Home page
description: Suzuka Ka's Game Development Portfolio
#lastmod: 2023-07-05
# resources:
#   - src: martin-martz-wRuhOOaG-Z4-unsplash.jpg
#     params:
#       cover: true # cover of the home page is used for OpenGraph cards, etc.
# profile_picture: "/images/profile-pictures/yo.jpg"
# profile_picture: "/images/profile-pictures/yo.jpg" # DEPRECATED This is not used
# main_classes : 'soft-triangles' # classes for <main> element. Allows customization of each page. Example of use: add a class from `fonts.scss` to change the page font. (consolas-font, handwritten-font, etc).
# background_video_filename: "blue-abstract.mp4"
# background_video_filename: "cosmos-lq.mp4"
# background_video_filename: "blue-abstract-lq.mp4"
# background_video_filename: "triangles-lq.mp4"
background_video_filename: "triangles-looped-lq.mp4"
# background_video_filename: "pixel-noise-lq.mp4"
# background_video_filename: "pixel-glitch-lq.mp4"
# background_video_filename: "glitch-lq.mp4"
# background_video_filename: "neon-dots-lq.mp4"
# background_video_filename: "constellation-bw-lq.mp4"
# background_video_filename: "water-stars-lq.mp4"
# background_video_filename: "sea-lq.mp4"
# background_video_filename: "pink-room-lq.mp4"
# background_video_opacity: .1
# background_video_opacity: .06
background_video_opacity: .07

menus:
  main:
    name: Home
    weight: -100
# sub-galleries on list pages are sorted by date and weight (descending)
---

<!-- {{< header text="*Suzuka Ka*" h=1 class="bloom-shadow-text" >}} -->

<!-- {{< img_caption img="suzuka-ka-logo-white.png" class="bloom-shadow" >}} -->
{{< img_caption img="suzuka-ka-logo-white.png" class="bloom-shadow link-no-decoration" style="margin-top:-40px; margin-bottom:-23px;" url="about" alt="Suzuka Ka Logo" >}}
<!-- {{< img_caption img="suzuka-ka-cb.png" class="bloom-shadow link-no-decoration" style="margin-top:-40px; margin-bottom:-23px;" url="about" alt="Suzuka Ka Logo" >}} -->
<!-- {{< img_caption img="suzuka-ka-cb-small.png" class="bloom-shadow link-no-decoration" style="margin-top:-40px; margin-bottom:-23px;" url="about" alt="Suzuka Ka Logo" >}} -->
<!-- {{< img_caption img="sign-squared.png" class="bloom-shadow link-no-decoration" style="margin-top:-40px; margin-bottom:-13px;" url="about" alt="Suzuka Ka Logo" >}} -->
<!-- {{< img_caption img="sign-suzuka-ka-suzukadev.png" class="bloom-shadow link-no-decoration" style="margin-top:-40px; margin-bottom:-23px;" url="about" alt="Suzuka Ka Logo" >}} -->


<!-- {{< img_caption img="suzuka-ka-logo-white-rotated.png" class="bloom-shadow" >}} -->


{{< images_hover_link img="/images/profile-pictures/yo.jpg" img_hover="/images/profile-pictures/yo_color.png" page="about" c0_dark=#A64951FF c1_dark=#EF454EFF c2_dark=#6e3656 c0_light=#fd7c26 c1_light=#EF454EFF c2_light=#f16c13 t1=2.2s fit=300 alt="Cartoon portrait of Suzuka Ka" >}}


{{< text_glitch text="Multimedia Engineer 🧠" time=10 rotation=901 font=1 sync=true intensity=0.1 >}} and {{< text_wavy text="multidisciplinary" time="1.0" freq="0.1" amp="5">}} <span class="pixel-font">{{< text_shimmer text="Game Developer" time=2.4 delay=.03 scale=1.3 blur=10 y=0 color1=orange color2=red color1-light=#ffde26 color2-light=red >}}</span> {{< text_rotate text="🎮" time=7.2  scale=1.5 >}} <br> with a {{< text_strong text="strong" font_weight=900 bloom_color=#00f7ff bloom_size=9 >}} passion for {{< text_handwritten text="ART & Creativity" scale=.1 rotation=40 font=3 frame_time=.3 time_variation=.10 spacing=.1  fx=1.3 >}} {{< text_handwritten text="🎨" rotation=360 scale=.1 offset=4 font=3 frame_time=.3 time_variation=.10 fx=1.0 >}} 

Read more **[about me]({{< relref "about-me.md" >}})** or [**check my work here**]({{< relref "my-work" >}})

<!-- TODO cambiar el link de "check my work here -->
<!-- (❌❌❌TODO❗❗❗❗❗❗❗❗❗❗❗❗❗❗❗: cambiar el link de "check my work here"❗) -->

<!-- ❌❌❌❗❌❌❌❗❌❌❌❗❌❌❌❗❌❌❌❗❌❌❌❗❌❌❌❗❌❌❌❗❌❌❌❗ -->
<!-- > ⚠️ <u>THIS **SITE** IS **UNDER DEVELOPMENT**</u> ⚠️ -->



<!-- > **Learn** from yesterday, **live** for today, **hope** for tomorrow. <cite>Albert Einstein</cite> -->

{{< quote "**Learn** from yesterday, **live** for today, **hope** for tomorrow." "Albert Einstein" >}}




<!-- [Articles]({{< relref "articles" >}}) &nbsp;&nbsp;&nbsp;| &nbsp;&nbsp;&nbsp;[Albums]({{< relref "galleries" >}}) &nbsp;&nbsp;&nbsp;| &nbsp;&nbsp;&nbsp;[Interviews]({{< relref "articles" >}}) -->




<!-- [2D]({{< relref "/galleries/art/2d">}}) -->

<!-- {{< album_categories title="3d-art, 2d-art" title="My favourite albums" align="right" >}} -->

{{< featured_album_big album="galleries/art/2d/pixel-art" cover="the-resilence-of-memory.png" pos1="50% 100%" pos2="50% 0%" zoom1="100%" zoom2="100%" t1="10s" t2="2.5s" >}}

<!-- {{< featured_albums albums="traditional-art, galleries/art/3d" >}} -->
<!-- {{< featured_albums albums="traditional-art, galleries/art/3d, my-work" >}} -->
<!-- {{< featured_albums albums="traditional-art, galleries/art/3d, my-work, galleries/art" >}} -->
{{< featured_albums albums="my-work, galleries/art" >}}

{{< header "Featured articles" 2 "center" >}}
{{< featured_articles "the-resilence-of-memory, szk-krita-pixel-art-suite" >}}

{{< link_box "galleries" "ALBUMS" false "sans-font" >}} 
{{< link_box "articles" "ARTICLES" false "sans-font" >}} 
{{< link_box "my-music" "MY MUSIC" false "sans-font" >}} 
{{< link_box page="manuals" text="MANUALS" class="sans-font" >}} 
<!-- {{< link_box "galleries" "INTERVIEWS" false "sans-font" >}}  -->

---
<!-- <br> -->



<!-- {{< link_card "the-resilence-of-memory" >}}
{{< link_card 
  url="the-resilence-of-memory"
  cover="cover.jpg"
  title="The Resilence of Memory"
  subtitle="Pixel Art process"
  url_text=""
  color="rgb(214, 98, 44)"
  hover_color="#eaeaea"
  text_color="#333"
>}} -->



<!-- {{< img_caption "insi.png" >}} -->
<!-- {{< img_caption img="insi.png" resize=x60 style="opacity: .4;" >}} -->



<!-- {{< articles_featured_simple "the-resilence-of-memory, szk-krita-pixel-art-suite" "holaa" >}} -->


<!-- ## Last Articles 📘 -->
<!-- {{< header "Last articles 📘" 2 "left" >}} -->
{{< header "Last articles 📘" 2 "center" >}}
<!-- {{< header "Last articles 📘" 2 "right" >}} -->

{{< last_articles_preview type="articles" n=5 emojis=true >}}


<br>
{{< img_caption img="insi-shadow.png" resize=x38 class="unselectable" alt="Mysterious logo that only Suzuka Ka knows what it means because is a message for himself" >}}