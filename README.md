# VQSA

This is a modified version of [VQSA](https://github.com/yangzhou321/VQSA) for personal usage.

## Environment Installation

1. Pull a PyTorch 1.13.1 Docker by running
```
docker pull cnstark/pytorch:1.13.1-py3.8.16-cuda11.7.1-devel-ubuntu20.04
```
2. Establish a Container and enter
```
docker run -dit --name vqsa --gpus all -v $PWD:/workspace -w /workspace --ipc=host --network host cnstark/pytorch:1.13.1-py3.8.16-cuda11.7.1-devel-ubuntu20.04 bash
docker exec -it vqsa bash
```
3. Install required packages
```
pip install imagecorruptions==1.1.2
pip uninstall -y opencv-python # Use headless version instead
pip install opencv-python-headless==4.13.0.92 tqdm==4.67.3
```
4. You need to manually fix some bugs in imagecorruptions. Find all "multichannel=True" and replace them with "channel_axis=2"

## Test on ILSVRC2012 validation set






Please note that we have recently found its performance to be quite satisfactory when the codebook size N = 1000. Considering its low parameter count and computational complexity, we recommend set N = 1000 for use. Additionally, we also have provided pre-trained checkpoints for reproduction. [Google Drive](https://drive.google.com/file/d/1R3ZQpkVP3rf4a67JgGPsWQFPult9hCRZ/view?usp=sharing). You can download the ckpt file and put it in checkpoints/SA.
