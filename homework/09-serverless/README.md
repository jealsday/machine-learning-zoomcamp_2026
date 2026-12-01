# Homework 9 - Serverless Deep Learning

Solution: [homework.ipynb](homework.ipynb) · Task: [homework.md](homework.md)

## Answers

| Question | Answer |
|---|---|
| Q1. Output node name | `output` |
| Q2. Target size | 200x200 |
| Q3. First value of the R channel | -1.056 |
| Q4. Local ONNX output | 0.728 |
| Q5. Lambda base image | `public.ecr.aws/lambda/python:3.13` |
| Q6. `straight_probability` from the container | 0.728 |

## How to run

Download the reference assets (not committed, see `.gitignore`):

```bash
PREFIX="https://github.com/alexeygrigorev/large-datasets/releases/download/hairstyle"
curl -fL -o hair_classifier_v1.onnx.data "${PREFIX}/hair_classifier_v1.onnx.data"
curl -fL -o hair_classifier_v1.onnx "${PREFIX}/hair_classifier_v1.onnx"
curl -fL -o sample.jpeg "https://habrastorage.org/webt/yf/_d/ok/yf_dokzqy3vcritme8ggnzqlvwa.jpeg"
sha256sum hair_classifier_v1.onnx hair_classifier_v1.onnx.data sample.jpeg
```

The checksums match [asset_manifest.json](asset_manifest.json).

Q1-Q4:

```bash
pip install -r requirements.txt
jupyter notebook homework.ipynb
```

Q6, Lambda container:

```bash
docker build -t mlzoomcamp-2026-serverless .
docker run --rm -p 9000:8080 mlzoomcamp-2026-serverless

curl -s -XPOST 'http://localhost:9000/2015-03-31/functions/function/invocations' \
  -H 'Content-Type: application/json' \
  -d '{"image_url":"https://habrastorage.org/webt/yf/_d/ok/yf_dokzqy3vcritme8ggnzqlvwa.jpeg"}'
# {"statusCode": 200, ..., "body": "{\"straight_probability\": 0.727697, \"straight\": true}"}
```

## Notes

- On my machine port 9000 was already used by another container, so I mapped the Lambda
  container to another host port (`-p 19000:8080`). The result is the same.

## What I learned

<!-- TODO: write a few lines in my own words -->
