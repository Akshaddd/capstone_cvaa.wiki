## POST /inference

### Description
Uploads an image and returns detected accessibility features.

### Request
- Content-Type: multipart/form-data
- Body: image file

### Response
{
  "detections": [
    {
      "label": "wheelchair",
      "confidence": 0.92
    }
  ]
}

## Notes
- Input is validated before processing
- Only supported file types are accepted
- Invalid inputs are rejected with errors