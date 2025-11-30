# Image Generation Agent Service

A Masumi-compliant agent service for AI-powered image generation using OpenAI's DALL·E 3 and Responses API. This service integrates with the Masumi Network payment system for blockchain-based payments and supports IPFS storage via Blockfrost.

## Features

- **Masumi API Standard (MIP-003) Compliance**: Full implementation of all required endpoints
- **Dual Image Generation Models**:
  - **DALLE**: Uses DALL·E 3 Images API (`dall-e-3`)
  - **OPENAI**: Uses Responses API with `image_generation` tool (`gpt-4o-mini`)
- **Blockchain Payments**: Integrated with Masumi payment service for Cardano-based payments
- **IPFS Storage**: Optional image upload to IPFS via Blockfrost (with automatic local file cleanup)
- **LangGraph Integration**: Agentic service layer using LangChain tools
- **FastAPI**: Modern async REST API with automatic OpenAPI documentation

## Architecture

```
┌─────────────┐
│   Client    │
└──────┬──────┘
       │
       ▼
┌─────────────────┐     ┌──────────────────┐
│  FastAPI Server │────▶│ Masumi Payment   │
│   (main.py)     │     │    Service       │
└────────┬────────┘     └──────────────────┘
         │
         ▼
┌─────────────────┐     ┌──────────────────┐
│ LangGraphService│────▶│ ImageGeneration  │
│ (langgraph_     │     │    Service       │
│   service.py)   │     └────────┬─────────┘
└─────────────────┘              │
                                  ▼
                         ┌──────────────────┐
                         │  OpenAI API      │
                         │  (DALL·E 3 /     │
                         │   Responses)     │
                         └──────────────────┘
                                  │
                                  ▼
                         ┌──────────────────┐
                         │ Blockfrost IPFS  │
                         │   (Optional)     │
                         └──────────────────┘
```

## Prerequisites

- Python 3.12+
- [OpenAI API key](https://platform.openai.com/api-keys)
- [Blockfrost API key](https://blockfrost.io/) (optional, for IPFS storage)
- [Masumi Payment Service](https://github.com/masumi-network/masumi-payment-service) deployed
- Cardano wallet with funds (for agent registration)

## Quick Start

### Local Development

1. **Clone and setup**:

```bash
git clone <repository-url>
cd image-generation-agent
```

2. **Install dependencies**:

```bash
uv venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
uv pip sync requirements.txt
```

3. **Configure environment**:

```bash
cp .env.example .env
# Edit .env with your configuration
```

Required environment variables:

```bash
# OpenAI
OPENAI_API_KEY=sk-...

# Masumi Payment Service
PAYMENT_SERVICE_URL=https://your-payment-service.up.railway.app/api/v1
PAYMENT_API_KEY=your-payment-api-key
AGENT_IDENTIFIER=your-agent-asset-id
SELLER_VKEY=your-seller-verification-key
NETWORK=preview  # or mainnet

# Blockfrost (optional, for IPFS)
BLOCKFROST_PROJECT_ID=your-blockfrost-project-id
```

4. **Get seller verification key**:

```bash
python get_payment_source_info.py
# Add SELLER_VKEY to .env
```

5. **Run the server**:

```bash
python main.py api
# or
uvicorn main:app --host 0.0.0.0 --port 8000
```

Server will be available at `http://localhost:8000`

- API docs: `http://localhost:8000/docs`
- Health check: `http://localhost:8000/health`

## Railway Deployment

### 1. Deploy Masumi Payment Service

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/masumi-payment-service-official?referralCode=padierfind)

- Use the Railway template or deploy manually
- Provide `BLOCKFROST_PROJECT_ID` in environment variables
- Wait for deployment (5+ minutes)
- Generate public URL in Settings > Networking
- Test at `/admin` or `/docs`
- **Important**: Masumi API endpoints must include `/api/v1/` in the URL

### 2. Deploy This Agent Service

1. Fork this repository
2. Create a new Railway project
3. Add this repository as a service
4. Configure environment variables (see above)
5. Set build command: `uv pip sync requirements.txt`
6. Set start command: `uvicorn main:app --host 0.0.0.0 --port $PORT`
7. Generate public URL

### 3. Register Agent

1. Top up your selling wallet in Payment Service admin panel
2. Register agent via Agent Service URL (see [Masumi docs](https://docs.masumi.network/))
3. Retrieve Agent ID (Asset ID)
4. Update `AGENT_IDENTIFIER` in Railway variables
5. Get `SELLER_VKEY` from Payment Service admin panel and add to variables

## API Endpoints

### Masumi Standard Endpoints (MIP-003)

#### `POST /start_job`

Initiates a new image generation job and creates a payment request.

**Request:**

```json
{
  "identifier_from_purchaser": "user-123",
  "input_data": {
    "prompt": "A gray tabby cat hugging an otter with an orange scarf",
    "model_type": "DALLE"
  }
}
```

**Response:**

```json
{
  "status": "success",
  "job_id": "uuid-string",
  "blockchainIdentifier": "payment-id",
  "submitResultTime": 300,
  "unlockTime": 600,
  "externalDisputeUnlockTime": 1200,
  "agentIdentifier": "asset-id",
  "sellerVKey": "verification-key",
  "identifierFromPurchaser": "user-123",
  "input_hash": "hash-string",
  "payByTime": 1800
}
```

#### `GET /status?job_id=<id>`

Check the status of a job.

**Response:**

```json
{
  "job_id": "uuid-string",
  "status": "completed",
  "payment_status": "completed",
  "result": "ipfs-hash-or-base64-image"
}
```

Status values: `awaiting_payment`, `running`, `completed`, `failed`

#### `GET /availability`

Check server availability and uptime.

**Response:**

```json
{
  "status": "available",
  "uptime": 3600,
  "message": "Server operational."
}
```

#### `GET /input_schema`

Get the expected input schema for `/start_job`.

**Response:**

```json
{
  "input_data": [
    {
      "id": "prompt",
      "type": "string",
      "name": "Image Prompt",
      "data": {
        "description": "Text description of the image you want to generate",
        "placeholder": "Generate an image of a gray tabby cat hugging an otter"
      }
    },
    {
      "id": "model_type",
      "type": "option",
      "name": "Model Type",
      "data": {
        "description": "Which image model to use",
        "values": ["OPENAI", "DALLE"],
        "default": "OPENAI"
      }
    }
  ]
}
```

### Additional Endpoints

#### `GET /health`

Simple health check endpoint.

#### `POST /generate_image`

Direct image generation endpoint (bypasses payment flow, useful for testing).

**Request:**

```json
{
  "prompt": "A futuristic cityscape at sunset",
  "model_type": "DALLE"
}
```

**Response:**

```json
{
  "ipfs_hash": "QmXxx...", // if IPFS upload succeeded
  "format": "png",
  "model_type": "DALLE",
  "saved_path": "assets/image_20240101_120000_abc123.png"
}
```

Or if IPFS upload failed:

```json
{
  "image_base64": "iVBORw0KGgo...",
  "format": "png",
  "model_type": "DALLE",
  "saved_path": "assets/image_20240101_120000_abc123.png"
}
```

## Usage Flow

### Standard Masumi Flow

1. **Client calls `/start_job`** with prompt and model type
2. **Service creates payment request** via Masumi Payment Service
3. **Client receives** `blockchainIdentifier` and payment details
4. **Client initiates payment** via Payment Service `/purchase` endpoint
5. **Service monitors payment** status automatically
6. **On payment confirmation**, service:
   - Generates image using OpenAI API
   - Uploads to IPFS (if Blockfrost configured)
   - Completes payment on Masumi
   - Updates job status
7. **Client polls `/status`** to get result (IPFS hash or base64)

### Testing Flow

```bash
# 1. Start a job
curl -X POST http://localhost:8000/start_job \
  -H "Content-Type: application/json" \
  -d '{
    "identifier_from_purchaser": "test-user",
    "input_data": {
      "prompt": "A serene mountain landscape at dawn",
      "model_type": "DALLE"
    }
  }'

# 2. Copy blockchainIdentifier from response, then initiate payment
# (via Payment Service /purchase endpoint)

# 3. Check job status
curl "http://localhost:8000/status?job_id=<job_id>"
```

## Image Generation Models

### DALLE (DALL·E 3)

- **API**: OpenAI Images API
- **Model**: `dall-e-3`
- **Size**: 1024x1024
- **Format**: PNG (base64 encoded)
- **Use case**: High-quality, detailed image generation

### OPENAI (Responses API)

- **API**: OpenAI Responses API
- **Model**: `gpt-4o-mini` with `image_generation` tool
- **Use case**: Agentic workflows with tool-based generation

## IPFS Storage

If `BLOCKFROST_PROJECT_ID` is configured:

1. Generated images are automatically uploaded to IPFS via Blockfrost
2. Images are pinned to prevent garbage collection
3. Local files are deleted after successful upload
4. Results return IPFS hash instead of base64 (when available)

To get your Blockfrost project ID:

1. Sign up at [blockfrost.io](https://blockfrost.io/)
2. Create a project
3. Copy the project ID to `BLOCKFROST_PROJECT_ID`

## Project Structure

```
.
├── main.py                 # FastAPI application & Masumi endpoints
├── image_service.py        # OpenAI image generation wrapper
├── langgraph_service.py    # LangGraph agentic service layer
├── blockfrost_service.py   # IPFS upload via Blockfrost
├── agentic_service.py      # Alternative service implementation
├── logging_config.py       # Logging configuration
├── get_payment_source_info.py  # Utility to get seller keys
├── test_api.py             # API tests
├── requirements.txt        # Python dependencies
├── pyproject.toml          # Project metadata
├── Procfile               # Railway deployment config
└── assets/                # Generated images (local storage)
```

## Development

### Running Tests

```bash
uv run pytest test_api.py -v
```

### Testing Image Generation Directly

```bash
# Test LangGraph service
python langgraph_service.py

# Test image service
python -c "from image_service import ImageGenerationService; import asyncio; service = ImageGenerationService(); print(service.generate_image('test prompt', 'DALLE'))"
```

### Code Style

The project uses standard Python formatting. Consider using:

- `black` for code formatting
- `ruff` for linting
- `mypy` for type checking

## Environment Variables Reference

| Variable                | Required | Description                                           |
| ----------------------- | -------- | ----------------------------------------------------- |
| `OPENAI_API_KEY`        | Yes      | OpenAI API key for image generation                   |
| `PAYMENT_SERVICE_URL`   | Yes      | Masumi Payment Service URL (must include `/api/v1`)   |
| `PAYMENT_API_KEY`       | Yes      | Payment service API key/admin token                   |
| `AGENT_IDENTIFIER`      | Yes      | Agent Asset ID from Masumi registration               |
| `SELLER_VKEY`           | Yes      | Seller wallet verification key                        |
| `NETWORK`               | Yes      | Cardano network: `preview` or `mainnet`               |
| `BLOCKFROST_PROJECT_ID` | No       | Blockfrost project ID for IPFS uploads                |
| `PAYMENT_AMOUNT`        | No       | Payment amount in lovelace (default: 1000000 = 1 ADA) |
| `PAYMENT_UNIT`          | No       | Payment unit (default: `lovelace`)                    |

## Troubleshooting

### Payment Service Connection Issues

- Verify `PAYMENT_SERVICE_URL` includes `/api/v1`
- Check Payment Service is running and accessible
- Verify `PAYMENT_API_KEY` is correct

### Image Generation Failures

- Verify `OPENAI_API_KEY` is valid and has credits
- Check API rate limits
- For OPENAI model type, ensure your API key has access to Responses API

### IPFS Upload Failures

- Verify `BLOCKFROST_PROJECT_ID` is set and valid
- Check Blockfrost project has IPFS quota available
- Service will fall back to base64 if IPFS fails

### Agent Registration Issues

- Ensure selling wallet has sufficient funds
- Verify `SELLER_VKEY` matches the wallet used for registration
- Check `AGENT_IDENTIFIER` matches the registered asset ID
