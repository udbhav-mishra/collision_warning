This project is to train an AI model which can warn the driver about the possibility of crash:
    -- take the dashcam video and speed of the vehicle and pridect if the vehicle in front is too close relative to speed
    -- compute the collision probability and warn the driver to adjust speed accordingly to prevent collision
    -- eg. if our car is too fast and the front vehicle is too close sudden break can cause accident
    -- using YOLOv8 object detection tool to detect CARS and NUMBERPLATES to approximately guess the distace
    -- for training used random dashcam images from google