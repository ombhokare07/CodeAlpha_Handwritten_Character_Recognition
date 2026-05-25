# CodeAlpha_Handwritten_Character_Recognition


An interactive web application that recognizes handwritten digits (0–9) in real-time. This project leverages a Convolutional Neural Network (CNN) built with TensorFlow/Keras on the classic MNIST dataset, paired with a lightweight Flask web backend and an HTML5 Canvas frontend.

 Features
* **Interactive Canvas:** Draw any single digit (0–9) directly onto the web interface.
* **Real-time Prediction:** Uses an asynchronous fetch API to send canvas data to the backend.
* **Deep Learning Engine:** Powered by a Convolutional Neural Network (CNN) designed for high-accuracy feature extraction.
* **Visual Confidence Meter:** Returns the predicted integer along with its calculated percentage confidence.


 Project Architecture

Handwritten_Recognition/
│
├── src/
│   ├── dataset.py        
│   ├── model.py        
│   └── train.py        
│
├── templates/
│   └── index.html        
│
├── app.py                
├── mnist_digits_model.keras 
├── .gitignore            
└── README.md            
