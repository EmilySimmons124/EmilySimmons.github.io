---
order: 9
title: "Other Small Projects"
excerpt: "A collection of smaller projects, including a custom phone case, a microfluidic mold, a self-flying drone, horse jumps, and a light switch locator light"
header:
  image: assets/img/other_projects/collage_banner.jpg
  teaser: assets/img/other_projects/collage_thumbnail.jpg
---

<style>
  html { scroll-behavior: smooth; }
  .osp p, .osp li { font-size: 0.88em; line-height: 1.6; }
  .osp li p { font-size: 1em; }
  .osp-intro { margin-bottom: 1em; }

  /* Project catalog */
  .osp-toc { display: flex; flex-wrap: wrap; gap: 0.6em; margin: 0.5em 0 2.5em; }
  .osp-toc a.osp-btn {
    display: inline-block; padding: 0.55em 1.1em; font-size: 0.8em; font-weight: 600;
    text-decoration: none; color: #2f4a6d; background: #eef3f9;
    border: 1px solid #c9d6e6; border-radius: 999px;
    transition: background 0.15s, color 0.15s, transform 0.15s;
  }
  .osp-toc a.osp-btn:hover { background: #2f4a6d; color: #fff; transform: translateY(-1px); }

  /* Project cards */
  .osp-project {
    position: relative; margin: 0 0 2.75em; padding: 1.4em 1.6em 1.2em;
    background: #fafbfc; border: 1px solid #dfe3e8; border-left: 6px solid #2f4a6d;
    border-radius: 10px; box-shadow: 0 2px 8px rgba(0,0,0,0.06);
    scroll-margin-top: 1.5em;
  }
  .osp-project h2 {
    margin-top: 0; padding-bottom: 0.35em; font-size: 1.3em;
    border-bottom: 1px solid #dfe3e8; color: #2f4a6d;
  }
  .osp-top { position: absolute; top: 1.1em; right: 1.4em; font-size: 0.7em; text-decoration: none; }

  /* Photo strips */
  .osp-photos { display: flex; flex-wrap: wrap; justify-content: center; gap: 8px; margin: 1em 0 0.4em; }
  .osp-photos a { display: block; line-height: 0; }
  .osp-photos img {
    height: 140px; width: auto; max-width: 100%; object-fit: cover;
    border-radius: 6px; border: 1px solid #dfe3e8; transition: transform 0.15s, box-shadow 0.15s;
  }
  .osp-photos img:hover { transform: scale(1.03); box-shadow: 0 3px 10px rgba(0,0,0,0.15); }
  .osp-cad { display: block; width: 100%; max-width: 640px; height: 380px; margin: 0.5em auto 0; border: 0; border-radius: 6px; }

  @media (max-width: 600px) {
    .osp-project { padding: 1.1em 1em 1em; }
    .osp-photos img { height: 105px; }
    .osp-top { position: static; display: block; margin-bottom: 0.5em; }
  }
</style>

<div class="osp" markdown="1">

<p class="osp-intro">This page collects several smaller projects I have completed through research, school, and at home. Click a project to jump to it.</p>

<nav class="osp-toc" id="osp-catalog">
  <a class="osp-btn" href="#phone-case">Custom MagSafe Phone Case</a>
  <a class="osp-btn" href="#microfluidic-mold">Microfluidic Mold for Bacteria Testing</a>
  <a class="osp-btn" href="#drone">Self-Flying Drone</a>
  <a class="osp-btn" href="#horse-jumps">Horse Jumps</a>
  <a class="osp-btn" href="#switch-light">Light Switch Locator Light</a>
</nav>

<div class="osp-project" id="phone-case" markdown="1">

<a class="osp-top" href="#osp-catalog">↑ Back to top</a>

## Custom MagSafe Phone Case

I designed and 3D printed a custom case for my own phone that protects it without getting in the way of the MagSafe wallet I use every day.

**Design Goals**:

* **MagSafe compatible.** The back of the case is only 1.2mm thick. Apple allows up to 2.1mm, but in testing my wallet was not held securely at 1.8mm.
* **Easy-to-press buttons.** Design 1 uses separate button inserts that can be customized in color and material, while Design 2 builds the buttons into the case for a better fit.
* **Secure fit.** The case matches my phone's exact dimensions, with a 1.75mm lip over the screen and slight compression on the sides. The profile dimensions were modeled parametrically so the fit was easy to adjust between prototypes.
* **Flexible material.** Printing in TPU makes the case easy to put on and take off, absorbs shock, and makes up for small fit errors, though TPU prints slowly and is prone to stringing.
* **Personal style.** A textured build plate gives the back a bumpy finish, the buttons, camera protector, and WHHFBK insert (a family motto) are printed in dual-color PLA, and the back has a heart pattern.

The case went through two prototypes before the final design. The first prototype fit well but needed larger button holes, a taller camera cover with more taper, and a thinner back for a stronger MagSafe hold. The second added the WHHFBK insert, and the final version deepened the button holes, added a version with built-in buttons, and added the heart pattern.

<div class="osp-photos">
  <a href="/EmilySimmons.github.io/assets/img/other_projects/phone_back.jpg" target="_blank"><img src="/EmilySimmons.github.io/assets/img/other_projects/phone_back.jpg" alt="Back of the phone case"></a>
  <a href="/EmilySimmons.github.io/assets/img/other_projects/phone_front.jpg" target="_blank"><img src="/EmilySimmons.github.io/assets/img/other_projects/phone_front.jpg" alt="Front of the phone case"></a>
  <a href="/EmilySimmons.github.io/assets/img/other_projects/phone_back2.jpg" target="_blank"><img src="/EmilySimmons.github.io/assets/img/other_projects/phone_back2.jpg" alt="Back of the phone case, design 2"></a>
  <a href="/EmilySimmons.github.io/assets/img/other_projects/phone_front2.jpg" target="_blank"><img src="/EmilySimmons.github.io/assets/img/other_projects/phone_front2.jpg" alt="Front of the phone case, design 2"></a>
  <a href="/EmilySimmons.github.io/assets/img/other_projects/phone_bottom.jpg" target="_blank"><img src="/EmilySimmons.github.io/assets/img/other_projects/phone_bottom.jpg" alt="Bottom of the phone case"></a>
  <a href="/EmilySimmons.github.io/assets/img/other_projects/phone_camera_covers.jpg" target="_blank"><img src="/EmilySimmons.github.io/assets/img/other_projects/phone_camera_covers.jpg" alt="Camera cover versions"></a>
  <a href="/EmilySimmons.github.io/assets/img/other_projects/phone_prototypes.jpg" target="_blank"><img src="/EmilySimmons.github.io/assets/img/other_projects/phone_prototypes.jpg" alt="Phone case prototypes"></a>
</div>

The Fusion 360 model of the phone case is embedded below.

<iframe class="osp-cad" src="https://vanderbilt643.autodesk360.com/shares/public/SH90d2dQT28d5b6028110b07d76ca583ad7a?mode=embed" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true" frameborder="0"></iframe>

</div>

<div class="osp-project" id="microfluidic-mold" markdown="1">

<a class="osp-top" href="#osp-catalog">↑ Back to top</a>

## Microfluidic Mold for Bacteria Testing

While volunteering in the Payne Lab, a biochemistry lab at Duke University, one of my projects was to improve the lab's ability to use microfluidic devices. Microfluidic devices are used to test how different materials and organisms interact. Their small size offers many benefits, but it also makes them difficult and costly to manufacture. 3D printing the molds for these devices can be a much more economical option.

The design included many small side channels attached to a main channel. The side channels were designed to trap bacteria, allowing us to test how the bacteria respond to being immersed in different mediums. The channels are only 5 microns thick, which made 3D printing the mold challenging. I designed the model in Fusion 360 and printed it at Duke University.

The design went through several iterations, including adding indicators for where to insert the supply tubes, adjusting the size and spacing of the side channels, and refining the ends where the tubes for adding and removing different mediums are inserted. The final mold can be easily cast and is more affordable and easier to use than commercial microfluidic devices.

<div class="osp-photos">
  <a href="/EmilySimmons.github.io/assets/img/other_projects/mold_cad_angle.jpg" target="_blank"><img src="/EmilySimmons.github.io/assets/img/other_projects/mold_cad_angle.jpg" alt="Mold CAD, angled view"></a>
  <a href="/EmilySimmons.github.io/assets/img/other_projects/mold_cad_top.jpg" target="_blank"><img src="/EmilySimmons.github.io/assets/img/other_projects/mold_cad_top.jpg" alt="Mold CAD, top view"></a>
  <a href="/EmilySimmons.github.io/assets/img/other_projects/mold_cad_channels.jpg" target="_blank"><img src="/EmilySimmons.github.io/assets/img/other_projects/mold_cad_channels.jpg" alt="Close-up of the side channels"></a>
  <a href="/EmilySimmons.github.io/assets/img/other_projects/mold_printed.jpg" target="_blank"><img src="/EmilySimmons.github.io/assets/img/other_projects/mold_printed.jpg" alt="Printed mold"></a>
</div>

</div>

<div class="osp-project" id="drone" markdown="1">

<a class="osp-top" href="#osp-catalog">↑ Back to top</a>

## Self-Flying Drone

In my high school robotics class, my partner and I spent a semester building and programming a self-flying drone. Because of our class's limited budget, we purchased an inexpensive drone kit along with several sensors to track the drone's location.

A GPS module, mounted on a plate above the drone to prevent interference, tracked the drone's position, and a Navio2 flight controller guided it along a preplanned path. The drone could take off, fly the route, and land without any human input. Because of the project's short timeframe, many components were quickly attached to the drone. With more time, I would make the design more robust and improve its appearance.

<div class="osp-photos">
  <a href="/EmilySimmons.github.io/assets/img/other_projects/drone_ground.jpg" target="_blank"><img src="/EmilySimmons.github.io/assets/img/other_projects/drone_ground.jpg" alt="Drone on the ground"></a>
  <a href="/EmilySimmons.github.io/assets/img/other_projects/drone_flying.jpg" target="_blank"><img src="/EmilySimmons.github.io/assets/img/other_projects/drone_flying.jpg" alt="Drone in flight"></a>
</div>

</div>

<div class="osp-project" id="horse-jumps" markdown="1">

<a class="osp-top" href="#osp-catalog">↑ Back to top</a>

## Horse Jumps

Horse jumps, like most horse equipment, are extremely expensive; a single jump can cost over $1,000. Instead of buying them, I designed and built my own. The jumps needed to adjust to a wide range of heights, be durable enough to be left outside for long periods of time, and be lightweight and easy to move.

The jumps use square PVC for the body and a wood base. To build them, I measured and marked each drilling location and used a drill press to keep every hole straight. I then built a wood support to create a strong base for the PVC to slide over. I also built a shorter set that uses wooden posts instead of PVC.

<div class="osp-photos">
  <a href="/EmilySimmons.github.io/assets/img/other_projects/jump_pvc.jpg" target="_blank"><img src="/EmilySimmons.github.io/assets/img/other_projects/jump_pvc.jpg" alt="PVC horse jump"></a>
  <a href="/EmilySimmons.github.io/assets/img/other_projects/jump_wood.jpg" target="_blank"><img src="/EmilySimmons.github.io/assets/img/other_projects/jump_wood.jpg" alt="Wooden horse jump"></a>
</div>

</div>

<div class="osp-project" id="switch-light" markdown="1">

<a class="osp-top" href="#osp-catalog">↑ Back to top</a>

## Light Switch Locator Light

Finding light switches in the dark can be challenging, so I created a small light that attaches to the back of a light switch cover and gives off just enough light to easily locate the switch.

My first version was simply a resistor and an LED wired together and hot-glued onto the switch cover. I then designed a mini custom PCB with a surface-mount LED, a resistor, and a power connector and glued it onto the back of the cover. Moving to a custom PCB made the circuit smaller and cleaner than the hot-glued prototype.

<div class="osp-photos">
  <a href="/EmilySimmons.github.io/assets/img/other_projects/switch_circuit.jpg" target="_blank"><img src="/EmilySimmons.github.io/assets/img/other_projects/switch_circuit.jpg" alt="Light switch circuit"></a>
  <a href="/EmilySimmons.github.io/assets/img/other_projects/switch_glow.jpg" target="_blank"><img src="/EmilySimmons.github.io/assets/img/other_projects/switch_glow.jpg" alt="Locator light glowing"></a>
</div>

</div>

</div>
