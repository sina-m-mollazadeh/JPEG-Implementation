# JPEG Compression Project

This repository is an educational, notebook-based exploration of the main ideas behind JPEG image compression. The implementation is in [`4041342325_SinaMollazadeh.ipynb`](4041342325_SinaMollazadeh.ipynb), which walks through each stage, displays intermediate results, and ends with a complete compression and reconstruction example.

> This is a JPEG-like learning implementation. It does not write or read standard `.jpg` bitstreams and is not a replacement for a JPEG codec.

## What the notebook covers

The notebook builds the following pieces using Python and NumPy:

1. Convert RGB pixels to YCbCr, separating luminance (Y) from chrominance (Cb and Cr).
2. Subsample and store chroma channels, then restore them with zero-order or first-order interpolation.
3. Implement one-dimensional DFT and DCT routines, their matrix forms, the inverse DCT, and two-dimensional DCT/IDCT transforms.
4. Process image blocks with an 8×8 quantization table, zig-zag ordering, and run-length encoding (RLE).
5. Apply the block compression to image channels and reconstruct an RGB image.

The final example uses chroma subsampling and a quantization strength to show the trade-off between a smaller representation and image quality. The notebook's `compare_size` helper estimates in-memory array sizes; it does not measure a serialized JPEG file or include all Python object and container overhead.

## Repository contents

| Path | Purpose |
| --- | --- |
| `4041342325_SinaMollazadeh.ipynb` | Main explanation, implementation, demonstrations, and output visualizations. |
| `images/lenna.png` | 512×512 RGB example image loaded by the notebook. |
| `assets/` | Figures referenced by the notebook: visual motivation (`optic_nerves.png`, `leaves.png`, `mountain.png`), RGB-to-YCbCr conversion, chroma subsampling, DCT coefficients, and JPEG zig-zag order. |
| `docs/DFT.pdf` | Two-page supplementary reading linked from the DFT section. |
| `1.png`, `2.png` | Additional PNG images included in the repository; the notebook does not reference them. |
| `pyproject.toml` | Poetry project metadata, Python requirement, and declared dependencies. |
| `poetry.lock` | Locked dependency versions for Poetry. |
| `requirements.txt` | Pinned pip dependencies. |
| `.vscode/settings.json` | VS Code spelling dictionary for technical terms used in the project. |

## Requirements and setup

The project metadata declares Python 3.13 or newer. The notebook metadata records a Python 3.12.11 kernel, so environments may need adjustment to match the interpreter available on your machine. Dependencies are listed in `pyproject.toml` and pinned in `requirements.txt`.

With pip, install the pinned packages:

```bash
python -m pip install -r requirements.txt
```

Then open `4041342325_SinaMollazadeh.ipynb` in Jupyter Notebook, JupyterLab, or VS Code with a Jupyter-capable Python environment. If your environment does not already include a notebook interface, install one separately (for example, `python -m pip install jupyterlab`). Select the Python kernel where the project dependencies are installed.

The notebook reads its sample image using the relative path `images/lenna.png`; start the notebook with this repository as the working directory so the path resolves. Run the cells from top to bottom because later sections use values and functions defined earlier.

For Poetry environments, install the project dependencies with:

```bash
poetry install
```

## Important implementation notes

- The notebook is an instructional implementation of JPEG concepts, not a standards-compliant codec. Its chroma sampling, interpolation, quantization, and RLE are simplified for demonstration.
- The notebook's introductory text says AI tools and libraries such as SciPy are forbidden for the original assignment. Follow the course or assignment rules when using this material. The shown notebook imports NumPy, Matplotlib, ImageIO, and Python standard-library modules; SciPy appears in the project dependency metadata but is not imported in the notebook code.
- The notebook contains plots and previously saved cell outputs. Re-running cells will regenerate the demonstrations and may replace those displayed outputs in your local notebook copy.
