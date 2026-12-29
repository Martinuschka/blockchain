# blockchain

This project provides a REST API and a simple website for understanding blockchain technology.

## Functionality

- The `/valid` endpoint checks whether the blockchain is valid.
- The `/get_chain` endpoint returns the complete blockchain.
- The `/mine_block` endpoint mines a new block and adds it to the blockchain.

The website is available at `localhost:5000`.

## Docker

The application must serve on host `0.0.0.0`.

```bash
sudo docker build -t blockchain-image .
sudo docker run -d --name=blockchain-api -p 5000:5000 blockchain-image
```

## Screenshots

![Application screenshot placeholder](./screenshots/placeholder.png)
