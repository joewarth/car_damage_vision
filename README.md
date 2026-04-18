# Car Damage Classifier

This project is a simple computer vision prototype built with `fastai` to classify stock car photos as either **damaged** or **undamaged**.

The workflow follows the general structure of the fastai "Is it a bird?" style project, adapted to a local Windows environment and a custom car image dataset collected with DuckDuckGo image search.

## Project Goal

The goal of this project is to build a very simple image classifier that can predict whether a car photo appears to show visible damage.

This is a lightweight proof of concept rather than a production-ready model. The emphasis is on:
- quickly collecting image data
- training a transfer learning model with fastai
- reviewing bad predictions
- testing the model on new random car photos
