## Experiment : Image Classification via Flattened ANN
**Hypothesis:** A deep dense network can classify low-resolution images by treating pixels as independent features.

**Architecture:**
- **Input:** Flattened 1D Vector ($Width \times Height$)
- **Layers:** 3 Hidden Dense Layers (128, 64, 32 units) with ReLU.
- **Outcome:** Successful on MNIST (92% Accuracy), but failed on complex datasets like CIFAR-10 due to loss of spatial hierarchy.


### ⚖️ Pros and Cons of Flattened ANNs

When using a standard Deep ANN for image tasks, the data must be "flattened" into a 1D vector. Below is an analysis of why this approach is often used as a baseline but rarely for production computer vision.

| Feature | Status | Reason |
| :--- | :--- | :--- |
| **Simplicity** | ✅ High | Easy to implement and computationally "cheap" for very small grayscale images (e.g., MNIST). |
| **Tabular Data** | ✅ High | Excellent performance if the "pixels" are actually independent features or structured records. |
| **Spatial Context** | ❌ Low | Flattening destroys the 2D relationship between neighboring pixels (e.g., an eye's position relative to a nose). |
| **Parameter Count** | ❌ Inefficient | For a $100 \times 100$ image, the first layer alone requires 10,000 weights *per neuron*, leading to "exploding" parameters. |
| **Translation** | ❌ Fragile | The model lacks "Invariance." If an object shifts slightly, the 1D pixel index changes completely, confusing the network. |In a Flattened ANN, each neuron in the input layer is tied to a specific pixel coordinate.|The essence of an object is not learnt by memorizing only pixel coordinates.
