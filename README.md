# Cyclone Intensity Prediction using CNN

This project implements a Convolutional Neural Network (CNN) to predict cyclone intensity from satellite images. The project utilizes a dataset stored in HDF5 and NumPy formats, performs data preprocessing, builds and trains a CNN model using TensorFlow/Keras, and evaluates the model's performance.

## Project Steps:

1.  **Install Necessary Libraries**: Installs required libraries including numpy, h5py, tensorflow, and scikit-learn.
2.  **Import Libraries and Mount Google Drive**: Imports the necessary Python libraries and mounts Google Drive to access the dataset files.
3.  **Load the Datasets from Google Drive**: Loads cyclone images from an HDF5 file and corresponding labels from a NumPy array file stored in Google Drive.
4.  **Data Preprocessing**:
    *   Inspects and filters labels to ensure they are numeric.
    *   Extracts and converts intensity labels to integers.
    *   Determines the number of unique intensity classes.
    *   Creates a `tf.data.Dataset` for efficient data handling.
    *   Normalizes image data and one-hot encodes labels.
    *   Splits the dataset into training and testing sets and batches them.
5.  **Build the CNN Model**: Defines a sequential CNN model architecture with convolutional, pooling, flatten, dropout, and dense layers. The model is compiled with the Adam optimizer and categorical crossentropy loss.
6.  **Train the Model**: Trains the CNN model on the prepared training dataset, validating on the test dataset.
7.  **Evaluate the Model**: Evaluates the trained model's performance on the test dataset, reporting the loss and accuracy.
8.  **Make a Prediction**: Demonstrates how to use the trained model to make a prediction on a sample image from the test set.
9.  **Save the Model**: (Intended step) Saves the trained model for future use.

This project provides a foundation for building and training a deep learning model for cyclone intensity prediction based on satellite imagery.
