# Setup of Juan's ComfyUI Discord Bot

# 1. Prerequisites

- Python 3.10+
- ComfyUI running and accessible over HTTP (default port 8188)
- A GPU (NVIDIA recommended) with sufficient VRAM
- Spare memory (RAM+VRAM) for ComfyUI: 8 GB bare minimum (SDXL only), 32 GB recommended (all models)
- A Discord bot token (create one at https://discord.com/developers/applications)
- An LLM endpoint (OpenAI-compatible API, LM Studio, etc.)

# 2. Install Python Dependencies

```bash
cd <folder where the bot is located>
python -m pip install -r requirements.txt
```

Or simply run `start.bat`, which auto-installs missing dependencies and generates `config.yaml` if it doesn't exist.

# 3. Configure `config.yaml`

The bot auto-generates `config.yaml` on first run with sensible defaults (and you can also use `config.example.yaml` as a template). After it appears, edit the following sections:

```yaml
comfyui:
  base_url: "http://<your-comfyui-ip>:8188"
discord:
  token: "<your-discord-bot-token>"   # or set DISCORD_TOKEN env var instead
owner:
  id: <your-discord-user-id>
llm:
  address: "<llm-server-address>"
  port: <port>
  # OR use a cloud API:
  # url: "https://api.openai.com"
  # scheme: "https"                 # if using address/port with an HTTPS endpoint
  # api_token: "sk-..."
  default_model: "<default-llm-model>"
  timeout: 300
  thinking_default: "medium"         # default reasoning effort for /gen_prompt
nsfw:
  image_check: true
  image_threshold: 0.3              # detection confidence [0..1] that flags an image as NSFW
  extra_terms: []                    # optional: extra NSFW keywords beyond the built-in list
```

# 4. Install ComfyUI Custom Nodes

Clone these repositories into ComfyUI's `custom_nodes/` folder:

| Custom Node | GitHub | Used By |
| --- | --- | --- |
| `ComfyUI-SeedVR2_VideoUpscaler` | https://github.com/numz/ComfyUI-SeedVR2_VideoUpscaler | SeedVR2 upscale workflow |
| `ComfyUI-FlashVSR_Ultra_Fast` | https://github.com/lihaoyun6/ComfyUI-FlashVSR_Ultra_Fast/ | FlashVSR upscale workflow |
| `KJNodes for ComfyUI` | https://github.com/kijai/ComfyUI-KJNodes | Ideogram 4 generator & prompt-gen workflow (provides `ResolutionSelector`, `CustomCombo`, `Ideogram4Scheduler`, `DualModelGuider`, `CFGOverride`, `ReferenceLatent`, `EmptyFlux2LatentImage`, `Flux2Scheduler`, `ImageScaleToTotalPixels`, `GetImageSize`, `Random Number`); Qwen Image 2.1 T2I & I2I (provides `PathchSageAttentionKJ`; `ResolutionSelector` for T2I) |
| `was-node-suite-comfyui` | https://github.com/ltdrdata/was-node-suite-comfyui | SDXL text-to-image workflow (provides `CLIP Input Switch` and `VAE Input Switch` used to route bundled vs. separate CLIP/VAE) |
| `AlekPet Nodes for ComfyUI` | https://github.com/AlekPet/ComfyUI_Custom_Nodes_AlekPet | Qwen Image 2.1 T2I (provides `GoogleTranslateTextNode` — translates the prompt auto → English before encoding) |
| `Comfyui-Qwen-Image-2.1-BlockCache-T8` | https://github.com/T8mars/Comfyui-Qwen-Image-2.1-BlockCache-T8 | Qwen Image 2.1 T2I (provides `QwenImage21BlockCacheT8` — block reuse between the guider and the KSampler) |
| `ComfyUI-Easy-Use` | https://github.com/yolain/ComfyUI-Easy-Use | Qwen Image 2.1 T2I (**required** — the reworked T2I workflow will not load without it) |

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/numz/ComfyUI-SeedVR2_VideoUpscaler
git clone https://github.com/lihaoyun6/ComfyUI-FlashVSR_Ultra_Fast
git clone https://github.com/kijai/ComfyUI-KJNodes
git clone https://github.com/ltdrdata/was-node-suite-comfyui
git clone https://github.com/AlekPet/ComfyUI_Custom_Nodes_AlekPet
git clone https://github.com/T8mars/Comfyui-Qwen-Image-2.1-BlockCache-T8
git clone https://github.com/yolain/ComfyUI-Easy-Use
```

Both Qwen Image 2.1 workflows patch attention with SageAttention (`PathchSageAttentionKJ`, `sage_attention: auto`), which needs the `sageattention` package in ComfyUI's Python environment:

```bash
python -m pip install sageattention
```
Depending on the exact Nvidia CUDA, Python and Pytorch version your backend runs on, this page has the exact SageAttention build for you: https://wildminder.github.io/AI-windows-whl/

# 5. Download Model Weights

Place these in ComfyUI's `models/` directories:

## Diffusion Models Weights

- Stable Diffusion XL
> Make sure to specify the correct name of the default checkpoint the bot will use in config.yaml

| Model File | Location | Used By |
| --- | --- | --- |
| [SDXL.safetensors](https://civitai.com/models/) | models/checkpoints/ | SDXL text-to-image & SDXL upscale (any SDXL checkpoint works, clicking will lead you to Civit.AI where you can pick up any model.) |
| [qwen_3_06b_base.safetensors](https://huggingface.co/circlestone-labs/Anima/blob/main/split_files/text_encoders/qwen_3_06b_base.safetensors) | models/clip/ | SDXL split-checkpoint text encoder (used when the checkpoint lacks a bundled CLIP - eg Anima models) |
| [qwen_image_vae.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/blob/main/split_files/vae/qwen_image_vae.safetensors) | models/vae/ | SDXL split-checkpoint VAE (used when the checkpoint lacks a bundled VAE - eg Anima models) |

- Ideogram

| Model File | Location | Used By |
| --- | --- | --- |
| [ideogram4_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/Ideogram-4/blob/main/diffusion_models/ideogram4_int8_convrot.safetensors) | models/unet/ (or models/diffusion_models/) | Ideogram 4 text-to-image |
| [ideogram4_unconditional_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/Ideogram-4/blob/main/diffusion_models/ideogram4_unconditional_int8_convrot.safetensors) | models/unet/ | Ideogram 4 (unconditional branch) |

- Z-Image Turbo & Base - Image Generation
> You only need to download one of these diffusion models, along with the VAE. NVFP4 is the lightest and fastest, while BF16 has the best quality.
> Make sure to specify the correct name of the default model the bot will use in config.yaml

| Model File | Location | Used By |
| --- | --- | --- |
| [z_image_turbo_bf16.safetensors](https://huggingface.co/Comfy-Org/z_image_turbo/blob/main/split_files/diffusion_models/z_image_turbo_bf16.safetensors) | models/diffusion_models | Z-Image **Turbo** BF16 (12.3 GB)
| [z_image_bf16.safetensors](https://huggingface.co/Comfy-Org/z_image_turbo/blob/main/split_files/diffusion_models/z_image_turbo_bf16.safetensors) | models/diffusion_models | Z-Image **Base** BF16 (12.3 GB)
| [z_image_turbo_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/z_image_turbo/blob/main/split_files/diffusion_models/z_image_turbo_int8_convrot.safetensors) | models/diffusion_models | Z-Image **Turbo** INT8 (6.2 GB)
| [z_image_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/z_image/blob/main/split_files/diffusion_models/z_image_int8_convrot.safetensors) | models/diffusion_models | Z-Image **Base** INT8 (6.2 GB)
| [z_image_turbo_nvfp4.safetensors](https://huggingface.co/Comfy-Org/z_image_turbo/blob/main/split_files/diffusion_models/z_image_turbo_nvfp4.safetensors) | models/diffusion_models | Z-Image **Turbo** NVFP4 (4.51 GB)
| [ae.safetensors](https://huggingface.co/Comfy-Org/z_image_turbo/resolve/main/split_files/vae/ae.safetensors) | models/vae | Z-Image VAE

- Qwen Image 2.1 - Image Generation and Editing
> You only need to download either the BF16 or INT8 diffusion model, along with the VAE. BF16 is best quality, INT8 is VRAM friendly.
> Make sure to specify the correct name of the default model the bot will use in config.yaml

| Model File | Location | Used By |
| --- | --- | --- |
| [qwen_image_2.1_bf16.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image-2.1/blob/main/diffusion_models/qwen_image_2.1_bf16.safetensors) | models/diffusion_models | Qwen Image 2.1 BF16 (14.2 GB)
| [qwen_image_2.1_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image-2.1/blob/main/diffusion_models/qwen_image_2.1_int8_convrot.safetensors) | models/diffusion_models | Qwen Image 2.1 INT8 Convrot (7.26 GB) - Recommended
| [qwen_image_2.1_vae_bf16.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image-2.1/resolve/main/vae/qwen_image_2.1_vae_bf16.safetensors) | models/vae | Qwen Image 2.1 VAE |
| [qwen-image-2.1-fix-1.0-comfy.safetensors](https://huggingface.co/e-n-v-y/Qwen-Image-2.1-Fix/blob/main/qwen-image-2.1-fix-1.0-comfy.safetensors) | models/loras/ | Qwen Image 2.1 **Fix LoRA** — default LoRA applied by `/qwen_image` and `/qwen_edit` (set `lora: ""` in config or pass `lora: none` to disable) |

- Flux 3 Klein - Image Generation and Editing
> Both the T2I (`/flux_image`) and Edit (`/flux_edit`, one or two images) workflows use the same diffusion model and VAE.
> Make sure the default model name in config.yaml matches the diffusion model file.

| Model File | Location | Used By |
| --- | --- | --- |
| [flux3-image-klein-base-int8-convrot.safetensors](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy/resolve/main/diffusion_models/flux3-image-klein-base-int8-convrot.safetensors) | models/diffusion_models/ | Flux 3 Klein T2I and Edit (INT8 Convrot base) |

- Ideogram and Flux 3 Klein VAE
> Both Ideogram and Flux 3 Klein use the same variable auto encoder.

| Model File | Location | Used By |
| --- | --- | --- |
| [flux2-vae.safetensors](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy/resolve/main/vae/flux2-vae.safetensors) | models/vae/ | Flux 3 Klein T2I / Edit and Ideogram 4 VAE |

## Text Encoders

- Z-Image Text Encoder

| Model File | Location | Used By |
| --- | --- | --- |
| [qwen3-4b_int8_convrot_fp16emixed.safetensors](https://huggingface.co/martin-rizzo/Qwen3-4B-INT8-ConvRot-ComfyUI/blob/main/qwen3-4b_int8_convrot_fp16emixed.safetensors) | models/text_encoders/ | Z-Image Text Encoder |

- Flux 3 Klein Text Encoders
> Both the T2I (`/flux_image`) and Edit (`/flux_edit`) workflows use both encoders: the 4B encoder conditions the image, and the 9B upsampler rewrites the prompt.

| Model File | Location | Used By |
| --- | --- | --- |
| [qwen3vl_4b_int8_convrot.safetensors](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy/resolve/main/text_encoders/qwen3vl_4b_int8_convrot.safetensors) | models/text_encoders/ | Flux 3 Klein main text encoder (T2I and Edit) |
| [qwen3.5_9b_flux3_prompt_upsampler_w4a8.safetensors](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy/resolve/main/text_encoders/qwen3.5_9b_flux3_prompt_upsampler_w4a8.safetensors) | models/text_encoders/ | Flux 3 Klein prompt upsampler (T2I and Edit; `/flux_image` runs it only with `enhance: true`) |

- Ideogram and Qwen Image 2.1 Text Encoders
> Both Ideogram 4 and Qwen Image 2.1 use Qwen 3 VL 8B as their text encoder. There are four distinct quantizations, higher quant means better prompt processing. INT8 is VRAM friendly, BF16 is best quality. You can also try W4A8 quant which is a 4 bit quant with 8 bit activations.

| Model File | Location | Used By |
| --- | --- | --- |
| [qwen3vl_8b_bf16.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image-2.1/blob/main/text_encoders/qwen3vl_8b_bf16.safetensors) | models/text_encoders/ | Qwen 3 VL 8B BF16 (17.5 GB) |
| [qwen3vl_8b_fp8_scaled.safetensors](https://huggingface.co/Comfy-Org/Ideogram-4/blob/main/text_encoders/qwen3vl_8b_fp8_scaled.safetensors) | models/text_encoders/ | Qwen 3 VL 8B FP8 Scaled (10.18 GB) |
| [qwen3vl_8b_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image-2.1/blob/main/text_encoders/qwen3vl_8b_int8_convrot.safetensors) | models/text_encoders/ | Qwen 3 VL 8B INT8 Convrot (9.35 GB) - Recommended |
| [qwen3vl_8b_w4a8.safetensors](https://huggingface.co/Comfy-Org/Qwen-Image-2.1/blob/main/text_encoders/qwen3vl_8b_w4a8.safetensors) | models/text_encoders/ | Qwen 3 VL 8B W4A8 (6.31 GB) |

## Upscalers

> SeedVR2 and FlashVSR nodes can auto-download their weights on first use.

| Model File | Location | Used By |
| --- | --- | --- |
| `seedvr2_ema_7b_sharp_fp8_e4m3fn_mixed_block35_fp16.safetensors` | models/SEEDVR2 (auto-downloaded by node) | SeedVR2 upscale |
| `ema_vae_fp16.safetensors` | models/SEEDVR2 (auto-downloaded by node) | SeedVR2 VAE |
| `FlashVSR-v1.1` | auto-downloaded by the FlashVSR node | FlashVSR upscale |

# 6. Start the Bot

```bash
start.bat
```

Or manually:

```bash
python main.py --allow-cors
```

The bot will sync its slash commands and begin listening for interactions.
