# latent-sound-lab

Experimental text-to-audio notebook project built around `stabilityai/stable-audio-open-1.0`.

This repo is intentionally minimal. The workflow that actually worked was:

- Kaggle GPU notebook
- Hugging Face gated model access
- Stable Audio generation with `stable-audio-tools`
- Gradio share link as the frontend

## What is in this repo

```text
.
├── notebooks/
│   └── latent_sound_lab_kaggle_workflow.ipynb
├── README.md
└── .gitignore
```

## Main workflow

1. Open the notebook at [notebooks/latent_sound_lab_kaggle_workflow.ipynb](notebooks/latent_sound_lab_kaggle_workflow.ipynb)
2. Enable GPU in Kaggle (Settings → Accelerator → GPU T4)
3. Run the install cells in order
4. Log in to Hugging Face with a token that has access to `stabilityai/stable-audio-open-1.0`
5. Run a short generation test to confirm the model loads
6. Launch Gradio with `demo.launch(share=True)`
7. Use the generated `gradio.live` URL directly in the browser

For this workflow, the Gradio share link is the frontend. No local backend needed.

## Controls


| Parameter       | What it does                                                 |
| --------------- | ------------------------------------------------------------ |
| Prompt          | Describe the audio you want                                  |
| Negative Prompt | What to avoid in the output                                  |
| Duration        | Length of generated audio in seconds (up to 45s)             |
| Diffusion Steps | More steps = higher quality, slower generation               |
| CFG Scale       | How strictly the model follows your prompt                   |
| Sampler         | Diffusion sampling algorithm — affects texture and character |
| Seed            | Fix a seed to reproduce a result                             |


## Notes

- This project was validated through a hosted Kaggle notebook workflow, not local laptop inference.
- Stable Audio Open is heavy enough that a CPU-only laptop is not a practical target.
- The Gradio share link is temporary and changes whenever the Kaggle session restarts.
- Kaggle free tier gives you 30 GPU hours per week, which is enough for a lot of experimentation.

## Hugging Face access

You need approval for `stabilityai/stable-audio-open-1.0` before the notebook can download the model. Request access at [huggingface.co/stabilityai/stable-audio-open-1.0](https://huggingface.co/stabilityai/stable-audio-open-1.0).

In the notebook, authenticate with:

```python
from huggingface_hub import login
login(token="YOUR_HF_TOKEN")
```



