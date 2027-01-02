# ![PolarResNet-WBC: Enhancing White Blood Cell Classification via Polar Image Encoding and Residual Learning](assets/project-banner.svg)

This project, undertaken as part of an internship at the National Institute of Technology, Tiruchirappalli (NIT Trichy), introduces **PolarResNet-WBC**, a deep learning framework for robust white blood cell (WBC) classification. It combines polar-domain preprocessing with a lightweight residual skip-connected Convolutional Neural Network (CNN) to enhance image analysis. This approach addresses common challenges in biomedical imaging, such as orientation variance and subtle morphological differences between cell types.

## Description

Accurate classification of WBCs is crucial for diagnosing a range of medical conditions, from infections to leukemia. Traditional methods, both manual and automated, often falter due to variations in cell orientation and scale in microscopy images. This project leverages a novel approach by transforming images into polar coordinates centered on each cell's nucleus, which naturally captures radial textures and provides rotation-invariant features. These transformed images are then fed into a custom-built residual learning network for classification.

## Methodology

The core of this project is a two-fold approach:

1.  **Polar Transformation**: Microscopy images are converted to polar coordinates. This preprocessing step enhances the radial features of the cells, making the model more robust to rotational variances commonly found in blood smear slides.

2.  **Residual Learning**: A lightweight CNN architecture with residual blocks is used for classification. These blocks, featuring both identity and projection skips, help mitigate the vanishing gradient problem and stabilize the training of deeper networks. The model was trained with a learning rate of 0.0001 and a batch size of 32 for optimal performance.

The implementation of this methodology can be found in the `cell-analysis.ipynb` notebook.

## Results

On a balanced five-class WBC dataset, the PolarResNet-WBC model achieved the following reported results:

* **Accuracy**: 99.67%
* **Precision**: 99.67%
* **Recall**: 99.68%
* **F1 Score**: 0.9967


## Usage

To run this analysis, you will need to have a Python environment with the following libraries installed:

* TensorFlow
* scikit-learn
* OpenCV
* NumPy
* Matplotlib
* Seaborn

The entire workflow, from data loading to model evaluation, is contained within the Jupyter Notebook file `cell-analysis.ipynb`. You can execute the cells sequentially to reproduce the results.

## Project files

[Analysis notebook](cell-analysis.ipynb) · [CNN architecture](CNN_architechture.png) · [Cell categories](Categories_of%20WBC.png)

![PolarResNet-WBC processing pipeline](model_flowchart.png)
