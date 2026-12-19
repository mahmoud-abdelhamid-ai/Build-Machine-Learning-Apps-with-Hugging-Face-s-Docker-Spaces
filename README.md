---
title: Ml Huggingface Docker
emoji: 📈
colorFrom: yellow
colorTo: red
sdk: docker
pinned: false
license: mit
---

# GPT-2 Text Generation API with FastAPI and Docker

A FastAPI-based text generation service using OpenAI's GPT-2 model, containerized with Docker and ready for deployment on Hugging Face Spaces. This application provides a simple REST API endpoint for generating text using the `openai-community/gpt2` model from Hugging Face Transformers.

## 🚀 Features

- **FastAPI Framework**: High-performance, easy-to-use web framework with automatic API documentation
- **GPT-2 Text Generation**: Uses OpenAI's GPT-2 model for natural language text generation
- **Docker Containerization**: Fully containerized application for consistent deployment
- **Hugging Face Integration**: Ready for deployment on Hugging Face Spaces
- **Interactive API Documentation**: Automatic Swagger UI documentation at the root endpoint
- **RESTful API**: Simple GET endpoint for text generation

## 🤖 Model Information

- **Model**: `openai-community/gpt2`
- **Task**: Text Generation
- **Framework**: Hugging Face Transformers
- **Model Size**: ~500MB (GPT-2 base model)

## 📋 Prerequisites

- Docker installed on your system
- Python 3.9 or higher (for local development)
- At least 2GB of available RAM (for model loading)
- Internet connection (for initial model download)

## 🛠️ Installation & Setup

### Option 1: Using Docker (Recommended)

1. **Clone the repository**:
   ```bash
   git clone https://github.com/mahmoud-abdelhamid-ai/Build-Machine-Learning-Apps-with-Hugging-Face-s-Docker-Spaces.git
   
   cd "Build Machine Learning Apps with Hugging Face's Docker Spaces"
   ```

2. **Build the Docker image**:
   ```bash
   docker build -t gpt2-text-generator .
   ```

3. **Run the container**:
   ```bash
   docker run -p 7860:7860 gpt2-text-generator
   ```

4. **Access the application**:
   - API Documentation: http://localhost:7860
   - Text Generation Endpoint: http://localhost:7860/generate?text=Your%20input%20text

### Option 2: Local Development

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd "Build Machine Learning Apps with Hugging Face's Docker Spaces"
   ```

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the application**:
   ```bash
   uvicorn app:app --host 0.0.0.0 --port 7860
   ```

## 📁 Project Structure

```
├── Dockerfile              # Docker configuration for containerization
├── app.py                 # FastAPI application with GPT-2 integration
├── requirements.txt       # Python dependencies
├── README.md             # Project documentation
└── README_HUGGINGFACE.md # Hugging Face Spaces configuration
```

## 🔧 API Usage

### Generate Text Endpoint

**Endpoint**: `GET /generate`

**Parameters**:
- `text` (string, required): Input text prompt for generation

**Example Request**:
```bash
curl "http://localhost:7860/generate?text=The future of artificial intelligence"
```

**Example Response**:
```json
{
  "output": "The future of artificial intelligence is bright and full of possibilities. With advances in machine learning..."
}
```

### Interactive Documentation

Visit `http://localhost:7860` to access the automatic Swagger UI documentation where you can:
- View all available endpoints
- Test the API directly from the browser
- See request/response schemas
- Download OpenAPI specifications

## 🐳 Docker Configuration Details

The Dockerfile includes several important configurations:

- **Base Image**: Python 3.9 official image
- **Security**: Runs as non-root user (UID 1000)
- **Port**: Exposes port 7860 (Hugging Face Spaces standard)
- **Working Directory**: `/home/user/app`
- **Startup Command**: `uvicorn app:app --host 0.0.0.0 --port 7860`

### Docker Build Process

1. **Dependencies Installation**: Installs all Python packages from requirements.txt
2. **User Setup**: Creates a non-root user for security
3. **Application Copy**: Copies source code with proper ownership
4. **Service Start**: Launches FastAPI with uvicorn server

## 🌐 Deployment on Hugging Face Spaces

This project is pre-configured for Hugging Face Spaces deployment:

### Automatic Deployment
1. Create a new Space on [Hugging Face](https://huggingface.co/spaces)
2. Choose "Docker" as the SDK
3. Upload all project files
4. The Space will automatically build and deploy

### Configuration Settings
- **SDK**: Docker
- **Port**: 7860 (automatically configured)
- **License**: MIT
- **Hardware**: CPU (can be upgraded to GPU if needed)

### First Run Notes
- Initial startup may take 2-3 minutes for model download
- The GPT-2 model (~500MB) will be cached after first use
- Subsequent starts will be much faster

## 📊 Dependencies

```
fastapi          # Web framework for building APIs
requests         # HTTP library for making requests
uvicorn[standard] # ASGI server for running FastAPI
sentencepiece    # Tokenization library
torch            # PyTorch deep learning framework
transformers     # Hugging Face transformers library
```

## 🔍 Troubleshooting

### Common Issues

1. **Model Download Timeout**:
   - Ensure stable internet connection
   - Model downloads automatically on first run

2. **Memory Issues**:
   - GPT-2 requires ~2GB RAM minimum
   - Consider using smaller models for limited resources

3. **Port Already in Use**:
   ```bash
   # Use different port
   docker run -p 8080:7860 gpt2-text-generator
   ```

4. **Docker Build Fails**:
   - Ensure Docker is running
   - Check available disk space (need ~3GB)

### Performance Optimization

- **CPU**: Model runs on CPU by default
- **GPU**: For GPU acceleration, modify Dockerfile to include CUDA support
- **Memory**: Increase Docker memory allocation if needed

## 🤝 Contributing

Contributions are welcome! Areas for improvement:

- Add support for different models
- Implement text generation parameters (temperature, max_length)
- Add batch processing capabilities
- Include model caching optimizations

## 📄 License

This project is licensed under the MIT License.

## 🔗 Resources

- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [Hugging Face Transformers](https://huggingface.co/transformers/)
- [GPT-2 Model Card](https://huggingface.co/openai-community/gpt2)
- [Hugging Face Spaces Documentation](https://huggingface.co/docs/hub/spaces)
- [Docker Documentation](https://docs.docker.com/)
