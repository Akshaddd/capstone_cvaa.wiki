## Model Overview
The project uses a YOLO-based object detection model to identify accessibility-related features.

## Classes (Demo)
- Wheelchair users
- Ramps
- Pathways
- Accessibility indicators

## Pipeline
1. Image received from backend
2. Passed into YOLO model
3. Model outputs bounding boxes and labels
4. Results are structured for reporting

## Limitations
- Limited dataset (demo scope)
- Accuracy varies with lighting and angle
- Some features require manual verification

## Future Improvements
- Expand dataset
- Improve model accuracy
- Add more accessibility classes