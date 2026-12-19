<p align="center">
  <img src="assets/isabel-logo-readme.png" alt="ISABEL AI logo" width="220">
</p>

<h1 align="center">ISABEL AI</h1>

<p align="center"><b>From Pixels to Intelligence.</b></p>

ISABEL AI (*Intelligent System for Advanced Blind Image Enhancement and Learning*) restores, sharpens and enlarges
blurry, compressed or low-resolution photos and short videos. It runs as a single Docker container on your own
computer: no GPU, no account, no cloud upload. Open a web page, drop a file, press **Enhance**.

- [Why "AI"?](#why-ai)
- [Highlights](#highlights)
- [Quick start](#quick-start)
- [Presets](#presets)
- [Using ISABEL AI](#using-isabel-ai)
- [Your files and privacy](#your-files-and-privacy)
- [License](#license)
- [How to purchase a license](#how-to-purchase-a-license)
- [Configuration](#configuration)
- [Performance](#performance)
- [Troubleshooting](#troubleshooting)
- [Credits](#credits)

## Why "AI"?

ISABEL AI is called AI because the enlargement and restoration are done by **trained neural networks**, not by a
classic resizing formula.

- **A standard image enlarger** (bicubic or Lanczos resizing, as in most photo editors) only computes new pixels as a
  weighted average of their neighbours. It cannot add detail that is not in the file: enlarged photos come out
  smooth or blurry, and noise and compression blocks are enlarged along with everything else.
- **ISABEL AI** uses deep-learning models ([Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN), and
  [GFPGAN](https://github.com/TencentARC/GFPGAN) for faces) that were trained on large numbers of image pairs, each a
  clean picture and a degraded copy of it (blurred, noisy, shrunk, compressed). The network analyses the content of
  your picture (edges, textures, faces, line art) and rebuilds plausible sharp detail that matches what it recognises.
  Because the training copies were degraded in many realistic ways, it can also work *blind*, on files whose damage is
  unknown, which is where the "Blind Image Enhancement" in the name comes from.

The result is sharper and cleaner than a plain enlargement. Since the added detail is inferred from what the model
learned and not recovered from the original scene, treat it as a well-informed reconstruction, not a measurement.

## Highlights

- **Eight ready-made presets** for photos, portraits, technical imagery, illustrations and videos. Pick the one that
  matches your file; the right AI model and sensible defaults follow automatically.
- **Photos and short videos.** Images: jpg, png, webp (transparency, grayscale and 16-bit png are handled). Videos: mp4,
  mov, webm, with the sound and frame rate kept.
- **Fine control when you want it.** Final scale from 1x to 4x, denoise strength, tile size (to fit your memory) and
  output format (jpg, png, webp; mp4 for videos).
- **See the difference.** A before/after slider for images, a video player for videos.
- **Live progress.** A step-by-step progress bar with tile or frame count and an estimated time left, and a **Cancel**
  button at any moment.
- **Reproducible.** Every result comes with a settings file you can download and load again later.
- **Private by design.** Your images are processed inside your container and are never uploaded anywhere. Results are
  removed automatically after 10 days.
- **Runs on a plain CPU.** Nothing to install except Docker.

## Quick start

**You need:** Docker with Compose, an amd64 (x86-64) computer, 4 or more CPU cores and 8 GB of RAM recommended (the
container is limited to 6 GB by default).

Create a folder for ISABEL AI and save this as `docker-compose.yml` inside it:

```yaml
services:
  isabel:
    image: ghcr.io/janaffolter/isabel-ai:latest
    container_name: isabel-ai
    user: "${PUID:-1000}:${PGID:-1000}"   # your user, so files in ./data belong to you (id -u ; id -g)
    ports:
      - "7860:7860"
    restart: unless-stopped
    mem_limit: 6g
    environment:
      TORCH_THREADS: 4                    # set to your number of CPU cores
      OMP_NUM_THREADS: 4
    volumes:
      - ./data:/data                      # results, your Install ID and your license
```

Then:

```bash
mkdir -p data
docker compose up -d
```

Open <http://localhost:7860>. The first start takes up to a minute. All AI models are already inside the image, so
nothing is downloaded when the container starts.

Prefer a single command?

```bash
mkdir -p data
docker run -d --name isabel-ai --restart unless-stopped \
  --user "$(id -u):$(id -g)" -p 7860:7860 --memory 6g \
  -e TORCH_THREADS=4 -e OMP_NUM_THREADS=4 \
  -v "$(pwd)/data:/data" \
  ghcr.io/janaffolter/isabel-ai:latest
```

| To... | Run |
|---|---|
| Update to the latest version | `docker compose pull && docker compose up -d` |
| Stop | `docker compose down` |
| See the logs | `docker logs -f isabel-ai` |

Updating keeps everything in `./data`: your results, your Install ID and your license.

## Presets

Two presets are free. The other six are unlocked by a [license](#license) and show a padlock until then. Hover a preset
for one second to see which model it uses and what it is for.

| Preset | Best for | Notes | Edition |
|---|---|---|---|
| **Photo, fast** | General photos and screenshots | The fastest option on a CPU. Adjustable denoise. | Free |
| **Video, general** | Videos of real scenes | Adjustable denoise. mp4 output. Face restoration is off to keep it fast. | Free |
| **Photo, max quality** | Natural photos where detail matters most | Much slower than Photo, fast. | License |
| **Portrait / people** | Photos of people | Restores faces. Slower. | License |
| **Faithful / technical** | Drone imagery, agronomy, measurements | Fewer invented details and a smoother result. png output. | License |
| **Illustration / Line art (2D)** | Drawings, logos, line art | Not meant for photographs. | License |
| **Light upscale x2** | A plain 2x enlargement | Fixed 2x scale. | License |
| **Video, animation** | Cartoons and animated clips | mp4 output. | License |

AI upscaling invents plausible detail. When you need results that stay close to the source, use **Faithful /
technical**.

## Using ISABEL AI

1. **Choose a preset** in the **Settings** card. The controls that do not apply to it are greyed out.
2. **Drop your file** in the **Original** pane (images: jpg, jpeg, png, webp; videos: mp4, mov, webm).
3. Adjust **Final scale**, **Denoise strength** and **Tile size** if you wish, and pick the **Output format**.
4. Press **Enhance**. The **Processing** section shows the model loading, then the progress with an estimated time
   left. Press **Cancel** to stop; the stop takes effect at the end of the current tile or frame.
5. Compare with the **before/after slider** (or play the video), then use **Save image** (**Save video** for videos).
   **Save settings** downloads a JSON file with every setting used, input and output sizes and the processing time.

Good to know:

- **Upload original** removes the loaded file and clears the results so you can start with another file. Your settings
  are kept.
- **Saved results** (a section under **Processing**) lists every result in `data/output` with a download link for each
  file, and can prepare a ZIP of all of them. Your browser cannot open folders on your computer, so to move results
  elsewhere either download them here or copy them from the `data/output` folder next to your `docker-compose.yml`.
- **Reset** restores the defaults of the current preset and clears the page.
- **Use saved settings** loads a settings file back into the controls and selects its preset.
- You can press **Enhance** again on the same original with other settings without uploading it again.
- **Tile size** splits large images into tiles so they fit in memory. Smaller tiles use less memory; `0` disables tiling.
- Jobs run one at a time; up to four more can wait in the queue.
- Photos larger than 2 megapixels are reduced before processing in the free edition (with a license the limit follows the
  memory your container has), and videos are limited to 20 seconds and 1280x720. See [Configuration](#configuration) to change these limits.

## Your files and privacy

- Your images and videos are processed inside the container on your computer. They are not uploaded anywhere.
- **Results** are kept in `./data/output` for 10 days and then deleted automatically. Each result is saved with its
  settings file.
- **The loaded original** is kept in `./data/input` so you can process it again. It is deleted when you click
  **Upload original** or **Reset**, and when you close or reload the page after a job has completed with it.
- **A job that did not complete** (cancelled, failed, or the container stopped) does not lose your file: the original
  stays in `./data/input` for 10 days, and the next time you open the page, or after a restart, it is loaded again as
  the original, ready to be processed. If several are waiting, the newest is loaded.
- Temporary video frames are deleted as soon as a job ends.
- Anonymous usage analytics are switched off.

## License

ISABEL AI is free to use with two presets. A license unlocks all eight.

| | Presets | Largest photo processed at full size | Price |
|---|---|---|---|
| **Free** | Photo, fast and Video, general | 2 megapixels | Free |
| **Licensed** | All eight presets | No fixed limit: as large as your available memory allows | 9 €, one-time payment |

Photos above the limit are reduced before processing; the page tells you when it will happen and why. A 2-megapixel
photo is about 1700x1200 pixels. With a license the limit follows the memory your container can use at that moment, so
a bigger `mem_limit` (or a machine with more RAM) means larger photos. As a guide, a 6 GB container takes about 5
megapixels with the 4x presets, and 16 GB takes about 17. The line at the end of the **Settings** section shows the
memory available and the limit that applies to the preset you selected.

A license is **lifetime** (no subscription) and covers **one installation**. There is no account and no sign-in.

### Activate your license

1. **Find your Install ID.** Open the **License** section in the page and copy your Install ID (it looks like
   `ISA-XXXX-XXXX-XXXX-XXXX`). It is created the first time the container starts and is stored in your `./data` folder.
2. **Get your key.** Send your Install ID to the author, see [How to purchase a license](#how-to-purchase-a-license).
   You receive a license key that is made for your installation.
3. **Activate it.** Paste the key into the **License key** field and click **Activate**. The status changes to
   *Pro license active*, the padlocks disappear and every preset is available straight away.

Instead of pasting it in the page, you can also set the key in your compose file or `.env` file:

```
ISABEL_LICENSE_KEY=ISABEL1.xxxxxxxx...
```

Your key shows the licensed email address in masked form (for example `j***@example.com`). **Remove license** in the
License section forgets the key stored on this installation.

Keep your `./data` folder when you update or recreate the container: it holds your Install ID and your activated
license. If you move to another computer or start with a new data folder, you get a new Install ID; contact the author
to receive a key for it.

## How to purchase a license

The license costs **9 €** (one-time payment, lifetime, one installation) and is paid through a secure **Stripe**
payment page.

1. Open the **License** section of the page and copy your **Install ID**.
2. Click **Get a 9€ license key using Stripe payment.** (or [use this link](https://buy.stripe.com/7sYdR8eUyg9ah0B6JK3wQ00)) and pay.
3. Send your Install ID and the email address you want the license registered to, by email:
   - **To:** jan.affolter@gmail.com
   - **Subject:** `ISABEL-AI : Request for license.`

   [Send the request by email](mailto:jan.affolter@gmail.com?subject=ISABEL-AI%20%3A%20Request%20for%20license.)
4. You receive your license key by email. Paste it in the **License** section and click **Activate**.

Licenses are issued by hand for now, so allow a little time for the reply. The **Contact the author** button in the
License section shows the same email address.

## Configuration

Settings are environment variables, set in your compose file (`environment:`) or with `-e` on `docker run`.

| Variable | Default | Meaning |
|---|---|---|
| `TORCH_THREADS` | 4 | CPU threads used for processing. Set it to your number of cores. |
| `OMP_NUM_THREADS` | 4 | Keep equal to `TORCH_THREADS`. |
| `RETENTION_DAYS` | 10 | Days after which results are deleted. |
| `ORIGINAL_TTL_HOURS` | 24 | Hours after which an abandoned original is deleted. |
| `MAX_UPLOAD_MB` | 200 | Maximum upload size. |
| `MAX_INPUT_PIXELS` | not set | Upper limit, in pixels, for the size of a photo processed at full size. Not set means 2,000,000 in the free edition and no fixed limit with a license (the available memory decides). When set, it applies to both editions, and the available memory can still lower it. |
| `MEMORY_LIMIT_MB` | not set | Memory limit in MB. You only need it when the limit cannot be read from inside the container (for example a limit set on a parent cgroup). The limit set with `mem_limit` or `--memory` is detected automatically. |
| `MAX_VIDEO_SECONDS` | 20 | Maximum video length. |
| `MAX_VIDEO_PIXELS` | 921600 | Maximum pixels per video frame (1280x720). |
| `ISABEL_LICENSE_KEY` | empty | Your license key (alternative to pasting it in the page). |

The container's port is 7860. To publish another port, change the left side of the mapping, for example `"8080:7860"`.
Memory is limited with `mem_limit` in the compose file (`--memory` with `docker run`). With a license, the size of the photos you can process grows with that limit.

## Performance

ISABEL AI runs on the CPU, so speed depends on your machine: more cores and a higher `TORCH_THREADS` help directly.
Processing time grows with the number of pixels. As a reference, measured on a small 2-core cloud machine:

| Job | Preset | Time |
|---|---|---|
| 256x256 photo, 2x | Photo, fast | about 0.6 s |
| 256x256 photo, 2x | Photo, max quality | about 10 s |
| 640x480 animated video, 181 frames, 2x | Video, animation | about 5.5 minutes |

The presets that use the larger models (**Photo, max quality**, **Portrait / people** and the other licensed photo
presets) take noticeably longer than **Photo, fast**. Face restoration loads an additional model the first time it is
used. After the first run of each model the page shows an estimate of the time needed.

## Troubleshooting

| Problem | What to do |
|---|---|
| The page does not open right after starting | Give the container up to a minute, then check `docker logs isabel-ai`. |
| Permission errors on `./data` | Run the container as your own user (`user: "1000:1000"`, with the values from `id -u` and `id -g`) and create the folder first with `mkdir -p data`. |
| Port 7860 is already in use | Change the left side of the port mapping, for example `"8080:7860"`, and open <http://localhost:8080>. |
| A large photo comes out smaller than expected | Photos above the limit are reduced first: 2 megapixels in the free edition, and with a license as much as the available memory allows. The page names the reason. Raise `mem_limit` to allow larger photos. With **Tile size** 0 the quality presets need far more memory, so use a tile size above 0 for large photos. If the limit seems too generous for your system, set `MEMORY_LIMIT_MB`. |
| The video is refused | Videos are limited by `MAX_VIDEO_SECONDS` and `MAX_VIDEO_PIXELS`. Trim or downscale the clip, or raise the limits. |
| The container runs out of memory | Lower **Tile size**, or raise `mem_limit`. |
| The key says it was issued for another installation | The Install ID changed (for example a new data folder). Send your current Install ID to the author to receive a matching key. |
| A preset shows a padlock | It needs a [license](#license). |

## Credits

ISABEL AI is built on excellent open-source work: [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN),
[GFPGAN](https://github.com/TencentARC/GFPGAN), [facexlib](https://github.com/xinntao/facexlib),
[BasicSR](https://github.com/XPixelGroup/BasicSR), [PyTorch](https://pytorch.org), [Gradio](https://www.gradio.app) and
[FFmpeg](https://ffmpeg.org). Their licenses apply to their respective components.
