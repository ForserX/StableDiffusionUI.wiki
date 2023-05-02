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
| logo.(png/jpg)    | Optional: Preview pick |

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
1. Execute from "Text to Image" items 1-4
![image](https://user-images.githubusercontent.com/13867290/235600723-2faecb3f-475e-4b8d-be67-9d9b581bfc45.png)
2. Click "From Image"
3. Set denoising value
4. Click "Make!" button