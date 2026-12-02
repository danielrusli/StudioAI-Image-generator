# StudioAI – AI Image Generator

## Project Overview

StudioAI is an AI-powered image generation and editing application built with **Stable Diffusion**, **PyTorch**, and **Streamlit**. It provides a chat-style interface where users can describe an image they want to create and then give follow-up instructions to modify the result.

The project is designed to run in **Google Colab** and uses **Ngrok** to expose the Streamlit application through a public URL.

## Features

### Image Generation
- Generate images from natural-language text prompts.
- Automatically enhance prompts (optional).
- Generate multiple images in one request, subject to the selected model's limits.
- Assign a random seed to each generation and display it so a result can be reproduced.
- Download generated images as PNG files.

### Image Editing
- Edit the current image using plain-English instructions.
- Remix an image to change its overall appearance or style.
- Zoom out by extending the image beyond its original borders.
- Undo the most recent image change.
- Paint a mask for manual inpainting when Advanced mode is enabled.
- Continue editing through follow-up messages in the chat interface.

### Model Support
The application supports two text-to-image models:

| Model | Purpose |
|---|---|
| Stable Diffusion XL (SDXL 1.0) | Higher-quality image generation; recommended when a compatible GPU is available. |
| Stable Diffusion 1.5 | Faster and lighter alternative, including as a fallback when a GPU is unavailable. |

Only one model is kept loaded at a time. Switching models or pipelines releases the previous model to help manage memory usage.

The editing tools use:
- **Stable Diffusion Inpainting** for masked image editing and outpainting.
- **InstructPix2Pix** for editing images from natural-language instructions.
- An image-to-image pipeline for remixing.

### Sampling Schedulers
Six schedulers are implemented:

| Scheduler | General purpose |
|---|---|
| DPM++ 2M Karras | Sharp detail and a good default balance. |
| Euler Ancestral (Euler A) | Creative and varied results. |
| Euler | Clean and predictable results. |
| DDIM | Smooth and consistent results. |
| UniPC | Fast generation with relatively few steps. |
| PNDM | Classic Stable Diffusion sampling method. |

The application automatically selects the number of inference steps and classifier-free guidance (CFG) scale for the chosen scheduler and model. Some scheduler options may be excluded for a particular model.

### Image Dimensions
Available presets:
- 512 × 512 (Square)
- 1024 × 1024 (Square)
- 1920 × 1080 (Landscape)
- 1080 × 1920 (Portrait)
- Custom dimensions

Custom dimensions can be selected from 64 to 4096 pixels. Values are entered in increments of 8. The application generates using a suitable model resolution and then crops or resizes the result to the requested dimensions where necessary.

### Advanced Controls
The optional Advanced panel provides additional settings, including:
- Model selection
- Number of images per generation
- Manual action selection (create, edit, remix, or zoom out)
- Automatic prompt enhancement toggle
- Additional negative prompt
- Manual inpainting mask controls

Without Advanced mode, the application uses its automatic defaults.

## Technologies Used

- **Python** – Main programming language.
- **PyTorch** – Deep learning framework.
- **Hugging Face Diffusers** – Stable Diffusion generation and image-editing pipelines.
- **Hugging Face Transformers** – Model and transformer ecosystem dependency.
- **Pillow (PIL)** – Image loading and manipulation.
- **Streamlit** – Web application interface.
- **streamlit-drawable-canvas** – Drawing masks for inpainting.
- **Ngrok / pyngrok** – Public tunnel to the Streamlit server.
- **Accelerate** – Model execution and optimization support.

## Project Structure

The notebook creates the following Python files:

```text
StudioAI/
├── Copy_of__imagegenerator_upgraded.ipynb
├── logic.py       # Model loading, generation, editing and prompt interpretation
└── app.py         # Streamlit user interface and chat interaction
```

`logic.py` and `app.py` are written from notebook cells using IPython's `%%writefile` command. Run those cells before launching the Streamlit application.

## Requirements

- Google Colab or another Python environment capable of running the dependencies.
- Python environment compatible with the installed PyTorch and Diffusers versions.
- Internet access to install packages and download model weights.
- A Hugging Face-compatible model download connection.
- An Ngrok account and authentication token for public access.
- A GPU is strongly recommended. SDXL is offered by the application only when CUDA is available. CPU execution uses the Stable Diffusion 1.5 option and may be considerably slower.

GPU memory availability affects which model, image dimensions, and number of images can be generated successfully.

## Installation and Setup

### 1. Open the notebook

Upload `Copy_of__imagegenerator_upgraded.ipynb` to Google Colab and open it.

### 2. Install dependencies

Run the **Prepare Dependencies** cell. It installs the required packages:

```bash
pip install pyngrok streamlit torch diffusers transformers
pip install streamlit_drawable_canvas==0.8.0 accelerate
```

The notebook also runs `nvidia-smi` to display the available NVIDIA GPU information.

### 3. Create the application files

Run the cells that write:
- `logic.py`
- `app.py`

Both files must be created in the same working directory.

### 4. Configure Ngrok

Create an Ngrok account and obtain an authentication token from the Ngrok dashboard.

In Google Colab:
1. Open the **Secrets** panel.
2. Add a secret named `NGROK_TOKEN`.
3. Paste your Ngrok authentication token as its value.
4. Enable notebook access to that secret.

The notebook reads the token using:

```python
from google.colab import userdata

token = userdata.get("NGROK_TOKEN")
```

Do not paste your authentication token into a public notebook or share it with others.

### 5. Launch StudioAI

Run the Ngrok configuration cell first, followed by the cell that launches Streamlit and creates the Ngrok tunnel.

The notebook starts Streamlit on port `8501` and prints a public URL. Open that URL in your browser to access StudioAI.

If the application does not load, check that:
- The Ngrok configuration cell completed successfully.
- `logic.py` and `app.py` exist in the current working directory.
- Streamlit started successfully on port `8501`.
- The required model files can be downloaded.
- Sufficient RAM and GPU memory are available.

## How to Use

1. Open the public StudioAI URL generated by Ngrok.
2. Enter a description of the image you want to create in the chat box.
3. Optionally specify a style or aspect ratio in your prompt.
4. Wait for the model to generate the image.
5. Download the result using the Download button.
6. Send another message to request an edit, remix, or zoom-out operation.

Example prompts:

```text
A futuristic city at sunset, cinematic lighting, 16:9
```

```text
Make it look like an anime illustration.
```

```text
Change the scene to nighttime.
```

```text
Zoom out and show more of the surrounding environment.
```

```text
Undo
```

To explicitly request a new image, start the message with:

```text
new image: a small robot exploring a forest
```

## Notes and Limitations

- The first generation or a switch between models and editing pipelines may take a minute or two while model weights load.
- Model weights are downloaded when needed, so the first run requires an internet connection.
- SDXL is more demanding than Stable Diffusion 1.5 in terms of GPU memory and generation time.
- SDXL supports up to two images per generation in this implementation; Stable Diffusion 1.5 supports up to four.
- Requested output dimensions may require cropping or resizing after generation.
- If GPU memory runs out, try a smaller image size or reduce the number of images.
- The application keeps a limited chat history and image-editing history during the active Streamlit session.
- The public Ngrok URL is associated with the active tunnel and may change when the tunnel is restarted.
- The notebook includes a cell for terminating active Ngrok tunnels.

## Closing the Application

To stop the application:
1. Run the notebook's Ngrok tunnel termination cell.
2. Stop the Streamlit process if it is still running.
3. End the Colab runtime when finished, if appropriate.

