<img src="assets/icon.svg" width="64" height="64" alt="">

# Ideogram 4.6 dev on Colab TPU

[Ideogram46_Colab_TPU.ipynb](Ideogram46_Colab_TPU.ipynb) is an experimental Colab notebook with an in-notebook interface for text-to-image generation and prompt-based image editing. The full FP8 diffusion transformer stays in TPU high-bandwidth memory throughout the 12 denoising steps. Qwen3-VL-8B encodes the prompt on CPU, and the VAE runs on the TPU.

## Run it in Colab

1. Sign in to Hugging Face and accept the terms on both the [bf16 checkpoint](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev) and the [FP8 checkpoint](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-fp8). [Create a read token](https://huggingface.co/settings/tokens) on the same account.
2. Save `Ideogram46_Colab_TPU.ipynb` to your computer. Open [Google Colab](https://colab.research.google.com/), choose **File → Upload notebook**, and select it.
3. Choose **Runtime → Change runtime type → TPU v5e-1**, then connect. Colab assigns hardware based on availability.
4. Open **Secrets** (the key icon), add `HF_TOKEN` with a read token from the same Hugging Face account, and enable notebook access. For a fine-grained token, enable **Read access to contents of all public gated repos you can access**.
5. Run the cells in order. If Colab prompts you to restart after **Install**, restart the session and resume at **Check the TPU**. That cell exercises FP8 weight conversion and attention. **Load the model** checks access to both repositories before downloading about 26 GB and prints the resident DiT weight size. Run it once per session.
6. Run **Open the interface**. Choose **Generate** for text-to-image, enter a prompt, and click **Generate**. For a first TPU check, try **1:1** and **Fast** for a `512 × 512` image. Choose **Custom** to enter a width and height in multiples of 16.
7. Choose **Edit**, upload one PNG, JPEG, or WebP, and wait for its filename to appear. If it never appears, upload the image through Colab’s Files sidebar, choose **Copy path** on the file, and paste it into **Colab path**. Describe the change and click **Edit image**. Edits keep the source proportions. **Auto** uses the source size within the model’s limits. Both sides must be at least 256 pixels after resizing.
8. Use **Download PNG** to save the preview. Change the seed for another result with the same prompt, or choose **Generate** to return to text-to-image. The exported PNG contains RGB pixels. A transparent cutout requires an alpha mask.

Both modes accept plain text or an Ideogram JSON caption. Automatic prompt expansion is disabled. [Ideogram prompting guide](https://github.com/ideogram-oss/ideogram4.6/blob/main/docs/prompting.md#json-caption-schema)

For a native **3840 × 2160** test, choose **Generate**, select **16:9** and **4K**, and click **Generate**. **9:16** produces **2160 × 3840**. A full 4K run may exceed the v5e-1’s 16 GiB of TPU memory.

For text-to-image, **Auto** uses Qwen on the CPU to choose a ratio and detail level from the prompt. Auto quality can choose **Fast**, **Balanced**, or **High**. The first Auto run downloads a 1.24 GB Qwen output head. Manual settings skip that download. Manual quality choices cap the longest side at 512, 768, 1024, or 3840 pixels. **Custom** accepts dimensions within Ideogram’s resolution limits. All choices use the 12-step sampler.

If **Load the model** reports HTTP 401 or 403, open the model page named in the error while signed in to the account that created `HF_TOKEN`. Request or confirm access, check the token permissions in step 4, then rerun the load cell. [Hugging Face gated model access](https://huggingface.co/docs/hub/models-gated)

The sampler and prompt encoder were tested on synthetic CPU inputs. Full-model TPU execution, peak memory, and generation speed still need a live Colab test.
