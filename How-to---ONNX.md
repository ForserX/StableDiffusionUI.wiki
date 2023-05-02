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