# FanArt ID

CS 160 Intro to AI capstone (Engineer pathway). Upload one fan-art image and the page says which Jujutsu Kaisen character it shows: Satoru Gojo, Yuji Itadori, Megumi Fushiguro, Nobara Kugisaki, or "other character." All 5 groups are ranked by percent, and if no group reaches 50% the page says "not sure."

## How it works

- `index.html` is the whole app. It runs the model in your browser with [ONNX Runtime Web](https://onnxruntime.ai/docs/tutorials/web/), loaded from the jsDelivr CDN.
- `model/` holds the fine-tuned model (`fanart_id_v4`), split into 5 parts so each file fits GitHub's upload limit. The page downloads and joins them.
- The image never leaves your device. Nothing is uploaded or saved.

## Results

The model passed 32 of 40 Creative Commons fan-art test images (80%). It does worse on sketch, chibi and ink styles. The "other character" group was trained on Aoi Todo only.

## Credits

- Base model: ConvNeXt-Tiny, pretrained on ImageNet, from [PyTorch torchvision](https://pytorch.org/vision/stable/models/convnext.html).
- Training data: [Jujutsu Kaisen Character Dataset](https://www.kaggle.com/datasets/angelirodriguez/jujutsu-kaisen-character-dataset) by angelirodriguez on Kaggle (MIT license).
- Test fan art was used under Creative Commons licenses and is not included in this repo.
