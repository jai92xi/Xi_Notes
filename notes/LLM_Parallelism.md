During a natural disaster, thousands of customers submit insurance claims simultaneously. Your LLM deployment experiences high traffic.
**What would you do?**

"Parallelism" helps here!
Let's assume we have an LLM with 4 layers, each having 10K parameters, and 2 GPUs.

## 1. Pipeline Parallelism (PP) 🔗

Split the layers between GPUs.
- GPU 1: Processes Layer 1 & 2.
- GPU 2: Processes Layer 3 & 4.
- GPU 1 sends intermediate outputs to GPU 2.
- Communication: Point-to-Point.
- TTFT: Can increase due to sequential processing.

## 2. Tensor Parallelism (TP) ⚡
Split the weights/computations inside each layer across GPUs.
- GPU 1: Stores and processes 5K parameters of each layer.
- GPU 2: Stores and processes the remaining 5K parameters.
- Both GPUs work on the same layer, and their results are combined where required.
- Communication: All-Reduce / Reduce-Scatter (depending on the operation).

## 3. Data Parallelism (DP) 🔄

Create multiple copies of the same model across GPUs.
- GPU 1: Complete model replica 1.
- GPU 2: Complete model replica 2.
- Incoming requests are distributed across replicas.

## 🎯 When would you choose which parallelism?

1. When individual layers are too large for one GPU → **TP**
2. When the model has many layers and needs to be distributed across GPUs → **PP**
3. When you need to handle more simultaneous users → **DP**

## 💡 Interview Questions

### Q1. Which parallelism would you choose for low TTFT?

**Answer:** Tensor Parallelism (TP), as multiple GPUs share the computation of each layer. However, communication overhead can reduce the benefit.

### Q2. Why can 8 GPUs perform worse than 4 GPUs with TP?

**Answer:**
- More communication between GPUs.
- Expensive All-Reduce operations.
- Insufficient GPU interconnect bandwidth.
- Less computation per GPU.

### Q3. How would you handle thousands of simultaneous insurance claims?

**Answer:**

- **DP:** Multiple model replicas.
- **TP:** If the model doesn't fit on one GPU.
- **Continuous Batching:** Process multiple requests efficiently.
- **Load Balancing:** Distribute incoming traffic.
- **Autoscaling:** Handle traffic spikes.
- **Monitoring:** Track TTFT, throughput, GPU utilization and error rates.
