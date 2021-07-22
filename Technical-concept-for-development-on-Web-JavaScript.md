+'s: web-based platform for easy sharing on multiple platforms, no custom hardware needed, prototype already constructed

-'s: performance hit of having be interpreted - non native code

This was the initial path for development, using the following platforms:

Software:
* [p5.js](https://p5js.org/) as overall integration library. [p5.SceneMangager](https://github.com/mveteanu/p5.SceneManager) for scene management.
* [ml5.js](https://ml5js.org/) (therefore [Tensorflow.js](https://www.tensorflow.org/js)) for [pose detection via the Posenet model](https://learn.ml5js.org/#/reference/posenet) and [person/background segmentation via the BodyPix model](https://learn.ml5js.org/#/reference/bodypix).
* [matter.js](https://brm.io/matter-js/) for particle physics simulation. <https://github.com/liabru/matter-attractors> for attractor physics. <https://github.com/liabru/matter-wrap> for wrapping the simulation around the display.

Hardware:
* [M1 Mac Mini with 16Gb memory and 256Gb hard drive](https://www.apple.com/mac-mini/specs/)
* [Logitech Brio Stream Webcam, Ultra HD 4K Streaming Edition](https://www.logitech.com/en-us/products/webcams/brio-4k-hdr-webcam.960-001105.html)

The project could migrate to [three.js](https://threejs.org/) if necessary for 100K or 1000K particle simulation.

References:
* <https://blog.tensorflow.org/2018/05/real-time-human-pose-estimation-in.html>
* <https://www.theverge.com/2020/11/17/21572418/google-chrome-run-natively-on-apples-arm-macs-m1>
* <https://medium.com/analytics-vidhya/m1-mac-mini-scores-higher-than-my-nvidia-rtx-2080ti-in-tensorflow-speed-test-9f3db2b02d74>
* <https://caffeinedev.medium.com/how-to-install-tensorflow-on-m1-mac-8e9b91d93706>
* <https://towardsdatascience.com/installing-tensorflow-on-the-m1-mac-410bb36b776>