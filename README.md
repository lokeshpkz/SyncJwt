# SyncJwt

**Cached Flask API for JWT Token Generation**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB.svg)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-2.3-000000.svg)](https://flask.palletsprojects.com/)

SyncJwt is a Python Flask API with `Flask-Caching`, AES encryption (`pycryptodome`), `PyJWT`, and Protocol Buffers (`app/proto/`) for generating and caching authentication JWT tokens.

> **Disclaimer:** Provided for educational and research purposes only. Do not pass or log real user credentials on untrusted hosts.

---

## Features

- **JWT Generation**: Authenticates and processes token payloads via `app/utils/gen_token.py` and `app/utils/response.py`.
- **In-Memory Caching**: Uses `Flask-Caching` (`SimpleCache`) with a 7-hour TTL (`25200` seconds).
- **Protobuf & AES Support**: Built with `protobuf` and `pycryptodome`.
- **Vercel Ready**: Includes `vercel.json` deployment configuration.

---

## Requirements

- Python 3.10+
- Dependencies in `requirements.txt` (`Flask`, `Flask-Caching`, `requests`, `pycryptodome`, `protobuf`, `PyJWT`, `colorama`)

---

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/lokeshpkz/SyncJwt.git
   cd SyncJwt
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run locally**
   ```bash
   python main.py
   ```
   The server starts on `http://0.0.0.0:5030`.

---

## API Endpoints

### Health Check
`GET /`
- Returns `JWT Token Generator API is running!`.

### Generate Token
`GET /token?uid=<uid>&password=<password>`

| Parameter | Required | Description |
| --- | --- | --- |
| `uid` | Yes | Account UID |
| `password` | Yes | Account password |

---

## Contributing & Security

- Please read [CONTRIBUTING.md](CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
- Report security concerns via [SECURITY.md](SECURITY.md).

## License

Licensed under the [MIT License](LICENSE).
