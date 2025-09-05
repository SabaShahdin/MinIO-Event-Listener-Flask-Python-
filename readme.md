# MinIO Event Listener (Flask + Python)

This is a lightweight **Flask app** that listens for **MinIO object storage events** (via webhook) and processes uploaded files.  
It fetches the object from MinIO, computes its **MD5 checksum**, and returns metadata about the object.  

---

## ✨ Features
- **Health check** endpoint  
- **Echo** endpoint (debugging JSON input)  
- **MinIO event** handler:  
  - Reads uploaded object  
  - Returns object size and MD5 hash  
- Minimal dependencies, runs inside Docker  

---

## 🚀 Running Locally

### Prerequisites
- Python 3.11+  
- [MinIO server](https://min.io/) running locally or remotely  

### Setup

git clone https://github.com/your-username/minio-flask-listener.git
cd minio-flask-listener

# (Optional) create a virtual environment
python -m venv venv
source venv/bin/activate   # Linux/macOS
venv\Scripts\activate      # Windows

# Install dependencies
pip install -r requirements.txt

# Run the app
python app.py
App will start at:  
👉 [http://localhost:8080](http://localhost:8080)

---

## 🐳 Run with Docker
### Build the image

docker build -t minio-listener .
### Run the container
docker run -d -p 8080:8080 \
  -e MINIO_ENDPOINT=minio:9000 \
  -e MINIO_ACCESS_KEY=miniokey \
  -e MINIO_SECRET_KEY=miniosecret \
  minio-listener

### 📂 Project Structure
.
├── app.py              # Flask app
├── requirements.txt    # Python dependencies
├── Dockerfile          # Docker build instructions
└── README.md           # Documentation

## 🔑 API Endpoints

| Method | Endpoint  | Description                                        |
|--------|-----------|----------------------------------------------------|
| GET    | `/health` | Health check (returns `OK`)                        |
| POST   | `/echo`   | Echo back posted JSON (for debugging)              |
| POST   | `/event`  | Handle MinIO object-created event & return metadata |

## 📊 Example MinIO Event Payload

{
  "Records": [
    {
      "s3": {
        "bucket": { "name": "my-bucket" },
        "object": { "key": "example.txt" }
      }
    }
  ]
}


### ⚡ Example /event Response
{
  "source": "object-event",
  "bucket": "my-bucket",
  "object": "example.txt",
  "bytes": 1234,
  "md5": "098f6bcd4621d373cade4e832627b4f6"
}

### 🛠️ Environment Variables

| Variable         | Default      | Description                     |
|------------------|-------------|---------------------------------|
| MINIO_ENDPOINT   | minio:9000  | MinIO endpoint (without `http`) |
| MINIO_ACCESS_KEY | miniokey    | MinIO access key                |
| MINIO_SECRET_KEY | miniosecret | MinIO secret key                |
