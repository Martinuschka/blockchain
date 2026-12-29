# blockchain

This project provides a REST API and a simple website for understanding blockchain technology.

## usage

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

python blockchain.py
```

## functionality

- The `/valid` endpoint checks whether the blockchain is valid.
- The `/get_chain` endpoint returns the complete blockchain.
- The `/mine_block` endpoint mines a new block and adds it to the blockchain.

The website is available at `localhost:5000`.

## docker

The application must serve on host `0.0.0.0`.

```bash
sudo docker build -t blockchain-image .
sudo docker run -d --name=blockchain-api -p 5000:5000 blockchain-image
```

## screenshots

![Application screenshot placeholder](./screenshots/blockchain_gui_crop.png)
