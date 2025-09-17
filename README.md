# Neural Operators for Solving PDEs
This repository contains a Jupyter Notebook (neural_operators.ipynb) that explores the use of Neural Operators to solve Partial Differential Equations (PDEs). The notebook specifically demonstrates the application of a Fourier Neural Operator (FNO) to solve the 1D heat equation.

## Project Description
Unlike traditional methods that discretize functions on a finite grid, Neural Operators are a class of models designed to learn a mapping between entire function spaces. This allows the model to generalize effectively to different resolutions and input functions, making them a powerful tool for scientific machine learning and physics simulations.

This project focuses on the 1D heat equation:

$$
  \frac{\partial u}{\partial t} = \nu\frac{\partial^2 u}{\partial x^2}
$$
 
The model is trained on a dataset of initial conditions and their corresponding solutions. It learns the operator that maps the initial function to the final solution function, enabling it to predict solutions for new, unseen initial conditions.

## Repository Structure
The repository is intentionally simple, containing only the essential files:

neural_operators.ipynb: The main Jupyter Notebook that contains all the code, problem descriptions, and visualizations.
