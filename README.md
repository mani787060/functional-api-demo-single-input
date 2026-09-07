# 🧠 Functional API Demo for Single Input

## 📌 Overview

**Functional API Demo for Single Input** is a deep learning experiment that demonstrates how to build a neural network using the **Keras Functional API**.

Unlike the Sequential API, which is mainly used for a simple layer-by-layer architecture, the Functional API provides more flexibility when designing neural networks. This project focuses on creating a model with a **single input** while understanding how inputs and layers are connected explicitly.

The notebook is designed as a practical introduction to the Keras Functional API and its model-building workflow.

---

## 🎯 Objective

The main objectives of this project are:

* Understand the Keras Functional API.
* Learn how to define an input layer explicitly.
* Build a neural network using connected layers.
* Understand the relationship between inputs, layers, and outputs.
* Learn how a Functional API model differs from a Sequential model.
* Understand the basic workflow for creating and compiling a Functional API model.

---

## 🧠 What Is the Keras Functional API?

The **Keras Functional API** is a flexible way to build neural networks by defining a computational graph.

Instead of simply adding layers one after another, we explicitly specify how the output of one layer becomes the input of another.

The basic structure is:

```text
Input
  │
  ▼
Dense / Hidden Layer
  │
  ▼
Dense / Output Layer
  │
  ▼
Output
```

A model is then created by connecting the input and output tensors.

---

## 🔹 Single-Input Model

This project focuses on a **single-input neural network**, where the model receives one input tensor.

Conceptually:

```text
Single Input
     │
     ▼
Hidden Layer(s)
     │
     ▼
Output Layer
     │
     ▼
Prediction
```

This provides a simple way to understand the core idea of computational graphs before moving toward more complex architectures.

---

## ⚙️ Project Workflow

The notebook follows the general Functional API workflow:

1. Import the required libraries.
2. Define the input shape.
3. Create the input tensor.
4. Connect the input to neural-network layers.
5. Define the output layer.
6. Create the model using the input and output tensors.
7. Inspect the model architecture.
8. Compile the model when required.
9. Train or test the model depending on the experiment.
10. Observe how the Functional API represents the model.

---

## 🆚 Sequential API vs Functional API

| Feature                           | Sequential API | Functional API |
| --------------------------------- | -------------- | -------------- |
| Simple layer stack                | ✅ Excellent    | ✅              |
| Explicit input/output connections | Limited        | ✅              |
| Multiple inputs                   | ❌              | ✅              |
| Multiple outputs                  | ❌              | ✅              |
| Branching architectures           | ❌              | ✅              |
| Shared layers                     | Limited        | ✅              |
| Complex architectures             | Less suitable  | ✅              |

The Functional API is particularly useful when the network architecture is more complex than a straightforward sequence of layers.

---

## 💡 Why Learn the Functional API?

The Functional API becomes important when working with modern deep learning architectures.

It can be used for:

* Multiple-input models.
* Multiple-output models.
* Branching networks.
* Shared layers.
* Skip connections.
* Encoder-decoder architectures.
* More complex computational graphs.

Therefore, understanding the Functional API provides a strong foundation for building advanced neural network architectures.

---

## 🛠️ Technologies Used

* **Python**
* **TensorFlow**
* **Keras**
* **NumPy**
* **Jupyter Notebook**

---

## 📂 Project Structure

```text
functional-api-demo-for-single-input/
│
├── functional-api-demo-for-single-input.ipynb
└── README.md
```

---

## 📚 Key Learning Outcomes

Through this project, I learned:

* The fundamental concept of the Keras Functional API.
* How to define model inputs explicitly.
* How tensors flow between different layers.
* How to connect input and output tensors.
* How to create a Keras model using the Functional API.
* The difference between Sequential and Functional API approaches.
* Why the Functional API is useful for complex neural-network architectures.

---

## 🚀 Possible Future Improvements

This experiment can be extended by:

* Building a Functional API model with multiple inputs.
* Creating models with multiple outputs.
* Implementing branching architectures.
* Experimenting with shared layers.
* Building residual/skip connections.
* Comparing Functional API and Sequential API models.
* Applying the Functional API to real-world classification and regression datasets.

---

## 📌 Project Purpose

This notebook is part of my **Deep Learning learning journey**, focusing on understanding how neural networks can be designed using Keras.

The goal is not only to use pre-built models but also to understand how different components of a neural network are connected together using the Functional API.

---

## ⭐ Final Takeaway

The **Keras Functional API** provides a flexible way to construct neural networks by explicitly connecting inputs, layers, and outputs. Even though this project uses a simple single-input architecture, it establishes the foundation needed to understand more advanced and complex deep learning models.
