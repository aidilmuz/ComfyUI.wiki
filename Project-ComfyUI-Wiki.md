This project showcases the generation of Naga Tasik Chini images using ComfyUI. The generated images are then edited into a video using CapCut.

# Workflow # 
### Generating Images 

* Steps: [20]
* Seed: [Random]
* Sampling Method: [Karras]
* Used the default workflow but added some improvements.

## Improvements

* Experimented with two different LoRas ([Pokemon Style](https://civitai.com/models/5115/pokemon-lora-ken-sugimori-style-for-fakemon-and-characters)   and also [Chinese Dragon Style](https://civitai.com/models/225915/chinese-dragon-lora))
 * I used Pokemon Style to have a cartoony feel to my images and for the Chinese Dragon style is to have a old and majestic feel.
* I used an advanced KSampler to control sampling steps, method, and seed for consistent results
* You can check out examples of the image generation [here](https://github.com/aidilmuz/ComfyUI/tree/master/Project/Images)

## Video Editing With Capcut

* Import the generated images into CapCut.

* Arrange images to create a smooth slideshow or animated sequence.

* Add transitions, music, text, or other effects to enhance storytelling.

* Export the final video to share or upload.

## Example Prompt

* [yellow dragon, lake, mountains, majestic]
* [yellow dragon, lake, mountains, pokemon artstyle]


