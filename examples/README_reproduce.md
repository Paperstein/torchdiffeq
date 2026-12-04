# Reproducing the MNIST ODE-Net / ResNet experiment (CPU, scaled down)

    uv venv --python 3.11 && uv pip install --python .venv/bin/python -e . -r examples/requirements.txt
    .venv/bin/python examples/odenet_mnist.py --network odenet --nepochs 3 --train_limit 10000 \
        --batch_size 64 --data_aug False --lr 0.05 --num_workers 0 --metrics_path metrics.json

The paper's setting is 160 epochs on all 60k images (GPU); `--train_limit`/`--nepochs` scale it down.
`metrics.json` holds `test_error_percent` (final) and `best_test_error_percent`.
