# Multimedia embedding explorer

An interactive **PyQt6 dashboard for exploring image collections through their CLIP embeddings**. Images are
embedded with OpenAI's CLIP (ViT-B/32) and projected to 2D with **UMAP** or **t-SNE**. You then select a
region of the map and immediately see which images and tags live there.

Built in 2023 as a group project for the Multimedia Analytics course of the MSc Artificial Intelligence
at the University of Amsterdam.

![Word cloud of the tags in a selected region](wordcloud.png)

## What you can do

- **Scatterplot** of every image in the embedding space. Drag a rectangle to select a region, and zoom and pan
  to look closer.
- **Word cloud** of the tags or captions of the selected points, so you can see what a cluster is *about*
- **Top-word buttons:** the most frequent words become buttons. Click one to highlight the images that carry it,
  and optionally hide everything else.
- **Image strip** with the selected images themselves
- Live statistics about the selection

All widgets talk to each other through Qt signals:

```mermaid
flowchart LR
    S[Scatterplot<br/>UMAP / t-SNE] -- selected points --> W[Word cloud]
    S -- selected points --> I[Image strip]
    W -- top words --> B[Word buttons]
    B -- highlight word --> S
    B -- highlight word --> I
```

## Datasets

Loaders in [`dataloading/`](dataloading) read a collection, compute CLIP image embeddings and store them as
HDF5 next to a pickled dataframe of metadata:

| Loader | Collection |
|---|---|
| `dataloading_CUB.py` | CUB-200-2011 birds |
| `dataloading_funda.py` | Funda housing ads (Dutch real estate) |
| `dataloading_openI.py` | Open-i chest X-rays with radiology report terms |
| `dataloading_similarPaintings.py` | Paintings with artist labels |

The datasets themselves are not included; download them from their original sources.

## Run it

```console
pip install -r requirements.txt
python dataloading/dataloading_CUB.py --help     # embed a dataset first
python main_window.py
```

Paths, sample size, the projection (`umap` or `tsne`), colours and fonts are set in [`config.ini`](config.ini).

## Team

Brammelien, Eva Gmelich Meijling, Robin van der Wal and Wouter Haringhuizen.
