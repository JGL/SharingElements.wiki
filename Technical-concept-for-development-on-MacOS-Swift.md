+'s: high performance, native code. No custom hardware required. Apple hardware easy to support. Low power, high performance M1. Useful example for the wider creative coding community

-'s: smaller developer community, less familiar language, particle and body tracking 

Software:

* [AVFoundation](https://developer.apple.com/documentation/avfoundation) for connecting to webcam and getting live video as a series of images 
* [Vision](https://developer.apple.com/documentation/vision) for Pose Estimation: <https://developer.apple.com/documentation/vision/detecting_human_body_poses_in_images>
* [SpriteKit](https://developer.apple.com/spritekit/) for 2D particle drawing and Physics simulation
* [Metal](https://developer.apple.com/metal/) for particle simulation to get to 100K or 1000K realtime, either native or using [Satin](https://github.com/Hi-Rez/Satin)

Hardware:

* [M1 Mac Mini with 16Gb memory and 256Gb hard drive](https://www.apple.com/mac-mini/specs/)
* [Logitech Brio Stream Webcam, Ultra HD 4K Streaming Edition](https://www.logitech.com/en-us/products/webcams/brio-4k-hdr-webcam.960-001105.html)

References:

* <https://developer.apple.com/videos/play/wwdc2020/10653> - "Detect Body and Hand Pose with Vision", WWDC 2020 talk, with source code for Hand Tracking, but not Body Tracking: <https://developer.apple.com/documentation/vision/detecting_hand_poses_with_vision>
* <https://developer.apple.com/videos/play/wwdc2021/10040> - "Detect people, faces, and poses using Vision", WWDC 2021 talk
* <https://developer.apple.com/videos/play/wwdc2020/10099> - "Explore the Action & Vision app", iOS app, WWDC 2020 talk
* <https://developer.apple.com/videos/play/wwdc2019/222> - "Understanding Images in Vision Framework", WWDC 2019 talk
* <https://developer.apple.com/videos/play/wwdc2017/506> - "Vision Framework: Building on Core ML", WWDC 2017, intro to Vision
* <https://developer.apple.com/machine-learning/models/> - see the PoseNet model here, with example MacOS project linked as well as the following tutorial: <https://developer.apple.com/documentation/coreml/detecting_human_body_poses_in_an_image> which then links to the updated "pure" Swift Apple code, using the Apple Vision API: <https://developer.apple.com/documentation/vision/detecting_human_body_poses_in_images>
* [Open Source Core ML models](https://developer.apple.com/machine-learning/models/) including PoseNet for pose detection and DeeplabV3 for image segmentation (human body foreground/background splitting).
* <https://flexmonkey.blogspot.com/2015/08/ios-live-camera-controlled-particles-in.html> - many particles reacting to the iPad camera
* Source for accessing "Facetime" camera on MacOS: <https://github.com/fbukevin/AccessCamera>
* Above source, but updated for Swift 5: <https://github.com/yagobonardi/AccessCamera>
* <https://medium.com/@barbulescualex/making-a-custom-camera-in-ios-ea44e3087563> - tutorial on making a custom camera app on iOS, with source: <https://github.com/barbulescualex/iOSCustomCamera>, also link to tutorial on CIFilters for affecting the image using Metal: <https://betterprogramming.pub/using-cifilters-metal-to-make-a-custom-camera-in-ios-c76134993316>, with source: <https://github.com/barbulescualex/iOSMetalCamera>
* <https://developer.apple.com/documentation/avfoundation/cameras_and_media_capture/avcam_building_a_camera_app> - AVCam example iOS app from Apple
* <https://izziswift.com/avfoundation-how-to-mirror-video-from-webcam-mac-os-x/> - flipping a webcam image so it feels "right" to visitors
* <https://izziswift.com/avfoundation-capturing-video-with-custom-resolution/> - using AVFoundation to capture at custom resolutions
* <https://www.appcoda.com/avfoundation-swift-guide/> - building a full screen camera app (iOS) using AVFoundation
* <https://flexmonkey.blogspot.com/2014/07/using-swift-and-sprite-kit-for-physics.html> - Swift and SpriteKit for physics
* <https://github.com/FlexMonkey/ParticleLab> - 4000K particles in Metal
* <https://github.com/christopherkriens/boids> - Boids in Swift
* <https://github.com/jVirus/spritekit-water-node> - SpriteKit water simulation 
* <https://github.com/jVirus/skcomponents-kit> - rope simulation in SpriteKit
* <https://github.com/jVirus/ios-spritekit-shader-sandbox> - SpriteKit shader sandbox
* <https://github.com/jeffreymorganio/spritekit-leaf-simulation> - SpriteKit leaf simulation - what happens if we try this with 1K, 10K, 100K, 1000K leaves?
* <https://pragprog.com/titles/tcswift/apple-game-frameworks-and-technologies/> - April 2021 textbook on "Apple Game Frameworks and Technologies - Build 2D Games with SpriteKit & Swift"
* <https://github.com/backslash-f/pragprog-apple-game-frameworks> - all the above examples ported from iOS to macOS
* <https://github.com/topics/spritekit?l=swift&o=desc&s=updated> - way of researching specific Apple API's on Github.
* <https://github.com/matteocrippa/awesome-swift>, <https://github.com/serhii-londar/open-source-mac-os-apps> and <https://github.com/dkhamsing/open-source-ios-apps>