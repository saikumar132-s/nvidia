# n├── .github/workflows/ci.yml       # Basic CI pipeline
├── data/
│   └── mock_survey_responses.csv  # Synthetic dataset (10,000+ long-form entries)
├── src/
│   ├── app/                       # Frontend & API (Streamlit / FastAPI)
│   ├── model/                     # Inference execution scripts (vLLM / TensorRT-LLM)
│   └── benchmarking/              # H200 vs Baseline latency/throughput comparison
├── Dockerfile                     # Contains NVIDIA CUDA base image configuration
├── requirements.txt               # e.g., vllm, torch, fastapi, pandas
└── README.md                      # Detailed setup instructions & hardware configuratividia
