🧠 Perceptron Classifier with PyTorch

A beginner-friendly introduction to linear classification, tensors, training loops, and decision boundary visualization.

📌 Project Overview

This project implements a single-layer perceptron using PyTorch to classify synthetic 2D data points.
It includes:

Building a perceptron model from scratch

Training with binary cross-entropy loss

Visualizing the learned decision boundary

Testing predictions on new data

Plotting tensors to understand PyTorch fundamentals

This is a great starter project for anyone learning machine learning and PyTorch.

🚀 Features

✔️ Custom perceptron class
✔️ Manual training loop
✔️ Scatter plot of data points
✔️ Automatically computed decision boundary
✔️ Handles vertical boundary cases
✔️ Tensor visualization tools
✔️ Test predictions on new inputs

📂 Project Structure
.
├── perceptron.ipynb        # Full notebook with training and visualization
├── tensor_basics.ipynb     # Understanding tensors (optional)
├── requirements.txt        # Install dependencies
├── LICENSE                 # MIT License
└── README.md               # Project documentation

🛠️ Installation
1️⃣ Clone the repository
git clone https://github.com/yapisango/perceptron-forwardpass-in-pytorch.git
cd <repo-name>

2️⃣ Install dependencies
pip install -r requirements.txt

3️⃣ Run the notebook

Open Jupyter or VS Code Notebook:

jupyter notebook

📘 Usage

Open perceptron.ipynb and run all cells.
The notebook will:

Generate synthetic training data

Train the perceptron

Plot the decision boundary

Test the model on custom new points

📊 Example Decision Boundary

The perceptron learns a straight-line boundary:

w1 * x1 + w2 * x2 + b = 0


Your notebook plots it along with the training data points.

🧪 Testing New Inputs

Example output:

New Input: [1.0 0.5] -> Predicted Class: 0 (Probability: 0.2123)
New Input: [3.5 4.2] -> Predicted Class: 1 (Probability: 0.9128)

📜 License

This project is licensed under the MIT License.
You are free to use, modify, and distribute it as long as you include the license.

🤝 Contributing

Pull requests are welcome! If you'd like to improve the project:

Fork the repo

Create a new branch

Commit your changes

Submit a PR

⭐ Acknowledgements

This project was created as part of learning PyTorch, machine learning fundamentals, and data visualization.