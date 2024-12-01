 # Adding New Modes to the Camera Application

This guide will walk you through the process of adding new modes to the camera application. The application is designed to be modular, allowing you to easily add new functionalities.

## Table of Contents
1. [Introduction](#introduction)
2. [Prerequisites](#prerequisites)
3. [Adding a New Mode](#adding-a-new-mode)
    - [Step 1: Define the Mode Button](#step-1-define-the-mode-button)
    - [Step 2: Implement the Mode Logic](#step-2-implement-the-mode-logic)
    - [Step 3: Update the Mode Choice Window](#step-3-update-the-mode-choice-window)
4. [Example: Adding a "Custom_Mode"](#example-adding-a-custom_mode)
5. [Conclusion](#conclusion)

## Introduction

The camera application is built using Python and PyQt5. It allows users to switch between different modes such as Photo Mode, Video Mode, Night Mode, etc. This documentation will guide you through the process of adding a new mode to the application.

## Prerequisites

Before you start, make sure you have the following:
- Python 3.x installed
- PyQt5 installed (`pip install PyQt5`)
- Picamera2 library installed (`pip install "picamera2[full]"`)
- GPIO Zero library installed (`pip install gpiozero`)

## Adding a New Mode

### Step 1: Define the Mode Button

First, you need to define a new mode button in the `ModeChoice` class. This button will allow users to select the new mode from the mode choice window.

1. Open the `ModeChoice` class in your code.
2. Add a new `ModeButton` instance for your new mode.

```python
class ModeChoice(QWidget):
    def __init__(self):
        super(ModeChoice, self).__init__()
        self.layout = QGridLayout()
        self.setStyleSheet("QPushButton { background: transparent; width: 90px; height: 95px; border: 1px solid transparent; border-radius: 20px;}")
        self.buttons = [
            ModeButton("Photo_Mode", self),
            ModeButton("Video_Mode", self),
            ModeButton("Night_Mode", self),
            ModeButton("Pano_Mode", self),
            ModeButton("Timelapse_Mode", self),
            ModeButton("Slowmo_Mode", self),
            ModeButton("Expos_Mode", self),
            ModeButton("Astro_Mode", self),
            ModeButton("Stabilized_Mode", self),
            ModeButton("Facereco_Mode", self),
            ModeButton("Posereco_Mode", self),
            ModeButton("Handreco_Mode", self),
            ModeButton("Algorithmic_Mode", self),
            ModeButton("Starpos_Mode", self),
            ModeButton("Motiondetect_Mode", self),
            ModeButton("Custom_Mode", self)  # Add your new mode button here
        ]
        self.add_buttons_to_layout()
        self.background_image = QPixmap("Gui_mode_choice_resized.png")
        self.new_actual_mode = "Photo_Mode"
```

### Step 2: Implement the Mode Logic

Next, you need to implement the logic for the new mode in the CameraPage class. This involves defining what happens when the new mode is selected.

1. Open the CameraPage class in your code.
2. Add a new method for your new mode.

```python
class CameraPage(QWidget):
    def __init__(self, mode_choice_window):
        super(CameraPage, self).__init__()
        self.mode_choice_window = mode_choice_window
        self.picam2 = picam2
        self.qpicamera2 = QGlPicamera2(self.picam2, width=800, height=480, keep_ar=False)
        self.button_capture_and_quit = Button(24, pull_up=True, hold_time=2)
        self.layout_h = QHBoxLayout()
        self.layout_h.addWidget(self.qpicamera2)
        self.setLayout(self.layout_h)
        self.button_capture_and_quit.when_held = app.quit
        self.button_capture_and_quit.when_released = self.on_button_release
        self.picam2.start()
        self.picam2.set_controls({"AfMode": 2, "AfTrigger": 0})
        self.recording = False

    def on_button_release(self):
        self.actual_mode = self.mode_choice_window.new_actual_mode
        self.check_mode_and_capture(self.actual_mode)

    def check_mode_and_capture(self, mode=None):
        actual_mode = mode
        if actual_mode == "Photo_Mode":
            self.capture_photo()
        elif actual_mode == "Video_Mode":
            self.capture_video()
        elif actual_mode == "Custom_Mode":
            self.capture_custom()  # Add your new mode method here
        else:
            print("Error, no mode detected and Gapsar's brain didn't want to adress the issue for now")

    def capture_photo(self):
        timestamp = datetime.datetime.now().strftime("%d%m%Y_%H%M%S")
        self.request = self.picam2.capture_request()
        self.request.save("main", '%s.jpg' % timestamp)
        self.request.release()
        print("picture taken")

    def capture_video(self):
        self.picam2.set_controls({"AfMode": 2, "AfTrigger": 0})
        timestamp = datetime.datetime.now().strftime("%d%m%Y_%H%M%S")
        if not self.recording:
            print("encoder starting")
            self.encoder = H264Encoder()
            self.encoder.output = FfmpegOutput('%s.mp4' % timestamp)
            self.picam2.start_encoder(self.encoder, quality=Quality.HIGH)
            self.recording = True
        else:
            self.picam2.stop_encoder()
            print("encoder stopped")
            self.recording = False
            print("video saved")

    def capture_custom(self):
        # Implement your custom mode logic here
        print("Custom mode activated")
```

### Step 3: Update the Mode Choice Window

Finally, ensure that the mode choice window is updated to include the new mode button.

1. Open the ModeChoice class in your code.
2. Ensure the new mode button is added to the layout.

```python
class ModeChoice(QWidget):
    def __init__(self):
        super(ModeChoice, self).__init__()
        self.layout = QGridLayout()
        self.setStyleSheet("QPushButton { background: transparent; width: 90px; height: 95px; border: 1px solid transparent; border-radius: 20px;}")
        self.buttons = [
            ModeButton("Photo_Mode", self),
            ModeButton("Video_Mode", self),
            ModeButton("Night_Mode", self),
            ModeButton("Pano_Mode", self),
            ModeButton("Timelapse_Mode", self),
            ModeButton("Slowmo_Mode", self),
            ModeButton("Expos_Mode", self),
            ModeButton("Astro_Mode", self),
            ModeButton("Stabilized_Mode", self),
            ModeButton("Facereco_Mode", self),
            ModeButton("Posereco_Mode", self),
            ModeButton("Handreco_Mode", self),
            ModeButton("Algorithmic_Mode", self),
            ModeButton("Starpos_Mode", self),
            ModeButton("Motiondetect_Mode", self),
            ModeButton("Custom_Mode", self)  # Ensure the new mode button is added here
        ]
        self.add_buttons_to_layout()
        self.background_image = QPixmap("Gui_mode_choice_resized.png")
        self.new_actual_mode = "Photo_Mode"

    def add_buttons_to_layout(self):
        for i, button in enumerate(self.buttons):
            self.layout.addWidget(button, i // 5, i % 5)
        self.layout.setContentsMargins(40, 30, 40, 30)
        self.layout.setVerticalSpacing(33)
        self.layout.setHorizontalSpacing(45)
        self.setLayout(self.layout)
```

## Example: Adding a "Custom_Mode"

Let's walk through an example of adding a new mode called "Custom_Mode".

1. Define the Mode Button:

```python
class ModeChoice(QWidget):
    def __init__(self):
        super(ModeChoice, self).__init__()
        self.layout = QGridLayout()
        self.setStyleSheet("QPushButton { background: transparent; width: 90px; height: 95px; border: 1px solid transparent; border-radius: 20px;}")
        self.buttons = [
            ModeButton("Photo_Mode", self),
            ModeButton("Video_Mode", self),
            ModeButton("Night_Mode", self),
            ModeButton("Pano_Mode", self),
            ModeButton("Timelapse_Mode", self),
            ModeButton("Slowmo_Mode", self),
            ModeButton("Expos_Mode", self),
            ModeButton("Astro_Mode", self),
            ModeButton("Stabilized_Mode", self),
            ModeButton("Facereco_Mode", self),
            ModeButton("Posereco_Mode", self),
            ModeButton("Handreco_Mode", self),
            ModeButton("Algorithmic_Mode", self),
            ModeButton("Starpos_Mode", self),
            ModeButton("Motiondetect_Mode", self),
            ModeButton("Custom_Mode", self)  # Add the new mode button
        ]
        self.add_buttons_to_layout()
        self.background_image = QPixmap("Gui_mode_choice_resized.png")
        self.new_actual_mode = "Photo_Mode"
```

2. Implement the Mode Logic:

```python
class CameraPage(QWidget):
    def __init__(self, mode_choice_window):
        super(CameraPage, self).__init__()
        self.mode_choice_window = mode_choice_window
        self.picam2 = picam2
        self.qpicamera2 = QGlPicamera2(self.picam2, width=800, height=480, keep_ar=False)
        self.button_capture_and_quit = Button(24, pull_up=True, hold_time=2)
        self.layout_h = QHBoxLayout()
        self.layout_h.addWidget(self.qpicamera2)
        self.setLayout(self.layout_h)
        self.button_capture_and_quit.when_held = app.quit
        self.button_capture_and_quit.when_released = self.on_button_release
        self.picam2.start()
        self.picam2.set_controls({"AfMode": 2, "AfTrigger": 0})
        self.recording = False

    def on_button_release(self):
        self.actual_mode = self.mode_choice_window.new_actual_mode
        self.check_mode_and_capture(self.actual_mode)

    def check_mode_and_capture(self, mode=None):
        actual_mode = mode
        if actual_mode == "Photo_Mode":
            self.capture_photo()
        elif actual_mode == "Video_Mode":
            self.capture_video()
        elif actual_mode == "Custom_Mode":
            self.capture_custom()  # Implement the new mode logic
        else:
            print("Error, no mode detected and Gapsar's brain didn't want to adress the issue for now")

    def capture_photo(self):
        timestamp = datetime.datetime.now().strftime("%d%m%Y_%H%M%S")
        self.request = self.picam2.capture_request()
        self.request.save("main", '%s.jpg' % timestamp)
        self.request.release()
        print("picture taken")

    def capture_video(self):
        self.picam2.set_controls({"AfMode": 2, "AfTrigger": 0})
        timestamp = datetime.datetime.now().strftime("%d%m%Y_%H%M%S")
        if not self.recording:
            print("encoder starting")
            self.encoder = H264Encoder()
            self.encoder.output = FfmpegOutput('%s.mp4' % timestamp)
            self.picam2.start_encoder(self.encoder, quality=Quality.HIGH)
            self.recording = True
        else:
            self.picam2.stop_encoder()
            print("encoder stopped")
            self.recording = False
            print("video saved")

    def capture_custom(self):
        # Implement your custom mode logic here
        print("Custom mode activated")
```

3. Update the Mode Choice Window:

```python
    class ModeChoice(QWidget):
        def __init__(self):
            super(ModeChoice, self).__init__()
            self.layout = QGridLayout()
            self.setStyleSheet("QPushButton { background: transparent; width: 90px; height: 95px; border: 1px solid transparent; border-radius: 20px;}")
            self.buttons = [
                ModeButton("Photo_Mode", self),
                ModeButton("Video_Mode", self),
                ModeButton("Night_Mode", self),
                ModeButton("Pano_Mode", self),
                ModeButton("Timelapse_Mode", self),
                ModeButton("Slowmo_Mode", self),
                ModeButton("Expos_Mode", self),
                ModeButton("Astro_Mode", self),
                ModeButton("Stabilized_Mode", self),
                ModeButton("Facereco_Mode", self),
                ModeButton("Posereco_Mode", self),
                ModeButton("Handreco_Mode", self),
                ModeButton("Algorithmic_Mode", self),
                ModeButton("Starpos_Mode", self),
                ModeButton("Motiondetect_Mode", self),
                ModeButton("Custom_Mode", self)  # Ensure the new mode button is added
            ]
            self.add_buttons_to_layout()
            self.background_image = QPixmap("Gui_mode_choice_resized.png")
            self.new_actual_mode = "Photo_Mode"

        def add_buttons_to_layout(self):
            for i, button in enumerate(self.buttons):
                self.layout.addWidget(button, i // 5, i % 5)
            self.layout.setContentsMargins(40, 30, 40, 30)
            self.layout.setVerticalSpacing(33)
            self.layout.setHorizontalSpacing(45)
            self.setLayout(self.layout)
```

## Conclusion

Adding new modes to the camera application is straightforward thanks to its modular design. By following the steps outlined in this documentation, you can easily extend the functionality of the application to include new modes. If you have any questions or need further assistance, feel free to open an issue or contact the maintainers.

Happy coding!