# Checkpoint
## Startup
Before starting the generation, it is necessary to convert from the original model to ONNX format.
![image](https://user-images.githubusercontent.com/13867290/235598051-60103bf6-caaa-4b18-a0b1-29ff1b698bc2.png)

1. Open convert wnd
2. Drop your (.ckpt/.safetensors/diffusers) model into form.
3. Check that the parameters are correct. 1 - the format of your model. 2. ONNX
4. Click to convert.
5. Wait while the program reports readiness

## Struct
| File/Folder | Useful information |
|-------------------|---------------------|
| cnet              | unet for ControlNet |
| feature_extractor |                     |
| safety_checker    | nsfw checker        |
| scheduler         |                     |
| text_encoder      |                     |
| tokenizer         |                     |
| unet              |                     |
| vae_decoder       | Default model VAE   |
| vae_encoder       | Default model VAE   |
| model_index.json  | Base model info     |
| logo.(png/jpg)    |Optional: Preview pic|

All models are forcibly optimized in float16 so that you have enough VRAM to use Textual Inversion/LoRA/LyCORIS/etc...

# Generation Mode
## Text to Image
![image](https://user-images.githubusercontent.com/13867290/235600009-9afc207a-19a1-471b-b959-c9f02d054f19.png)
1. Setup prompt
2. Setup negative prompt
3. (Optional) Set sampler, size, steps count, image count, etc...
4. (Optional) Set upscaler type and up-value
5. Click "Make!" button

## Image to Image
1. Execute from "[Text to Image](https://github.com/ForserX/StableDiffusionUI/wiki/How-to---ONNX#text-to-image)" items 1-4
![image](https://user-images.githubusercontent.com/13867290/235600723-2faecb3f-475e-4b8d-be67-9d9b581bfc45.png)
2. Click "From Image"
3. Set denoising value
4. Click "Make!" button

## Inpaint 
1. Execute from "[Text to Image](https://github.com/ForserX/StableDiffusionUI/wiki/How-to---ONNX#text-to-image)" items 1-4
![image](https://user-images.githubusercontent.com/13867290/235601555-2db2cec6-6ddc-45d2-a2d9-1221e8be8712.png)
2. Click "From Image"
3. (Optional) Set denoising value
4. Make mask (Paint, Paint.NET, Photoshop, Gimp, etc...)
5. Drop mask to mask box (*.png file)
6. Click "Make!" button

## Pix2Pix
1. Execute from "[Text to Image](https://github.com/ForserX/StableDiffusionUI/wiki/How-to---ONNX#text-to-image)" items 1-4
![image](https://user-images.githubusercontent.com/13867290/235602826-a84d07f1-e6df-4fd5-b841-e59f81978ed1.png)
2. Click "From Image"
3. (Optional) Set denoising value
4. Enable "Pix2Pix"
5. Click "Make!" button

## ControlNet
1. Execute from "[Text to Image](https://github.com/ForserX/StableDiffusionUI/wiki/How-to---ONNX#text-to-image)" items 1-4
![image](https://user-images.githubusercontent.com/13867290/235603723-53667f4f-7b5e-4790-abbe-f0872208329c.png)
2. Enable ControlNet
3. Set mode
4. Set input pictures
* Face: models/OpenFaces
* Pose: models/OpenPose
* Other: models/controlnet/gen/(mode name)

### Generation preset 
![image](https://user-images.githubusercontent.com/13867290/235604119-b0aeab50-22c0-4c66-8f34-a0c7334771e2.png)
1. Load image
2. Set preset type
3. Make preset 

# Model Extension
## LoRA/LyCORIS
**LoRA** - Low-Rank Adaptation of Large Language Models
**LyCORIS** - Lora beYond Conventional methods, Other Rank adaptation Implementations for Stable diffusion.
### Supported formats
| Name    | Format            |
|---------|-------------------|
| LoRA    | 1x1               |
|         | 1x1 + int alpha   |
|         | 3x3               |
|         | 3x3 + int alpha   |
| LyCORIS | Conventional LoRA |
|         | LoHA              |
### Use
1. Drop your .safetensors file to models/lora/
* (Optional) You can make subdirectory

![image](https://user-images.githubusercontent.com/13867290/235980538-b869e3d5-29dd-483e-ae98-9a213011678c.png)

2. Select subdirectory
3. Select LoRA model
4. Set LoRA apply weight
5. Click "Apply"

## Textual Inversion
### Formats
* Сoncept
* String2Token
* Embeddings Params

### Use
1. Drop your *.pt/*.safetensors file to models/

![image](https://user-images.githubusercontent.com/13867290/236198082-c3557579-63a0-4255-b18d-ac7801ca415d.png)

2. Select your file 
3. Set TI weight (1-200)
4. Apply tag to prompt 
5. (Optional) Delete the tag if it is no longer needed.
6. (Optional) Move tag to negative prompt if you need it