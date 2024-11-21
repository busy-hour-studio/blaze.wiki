<h1 align='center'>🔥 Blaze</h1>
<div align='center'>
An event driven framework for 🔥 Hono.js
</div>

<h2 id="table">Table of Contents</h2>

- <a href="why">Why Benchmarking?</a>
- <a href="how">How To Benchmarks?</a>

<h2 id="why">Why Benchmarking?</h2>

Benchmarking a framework is important for several reasons, especially in the context of software development where performance, scalability, and efficiency are critical. Here's why benchmarking a framework matters:

### 1. Performance Evaluations

> By benchmarking a framework, you can see how the framework handling multiple requests and how much the latency does the framework had.

### 2. Identifying Bottlenecks

> By benchmarking a framework, you can see if there is a bottleneck on the framework or not. For example, Blaze is built-in on top of Hono. Which means Blaze performance should not be far behind Hono.

### 3. Tool Selection for Specific Use Cases

> By benchmarking a framework, you can find which framework that suit with your requirement whether is it the throughput, the latency, or any benchmarks metrics that you want to use.

<h2 id="how">How To Benchmarks?</h2>

For benchmarking Blaze, what you need to do is simply by following instructions:

1. Clone the repository into your local
2. Use PNPM to install all the necessary package for Blaze
```bash
pnpm install
```
3. Build the frameworks
```bash
pnpm run build
```
4. Install all the necessary package on Benchmarks directory
```bash
cd benchmarks
pnpm install
```
5. Run the benchmarks on Benchmarks directory
```bash
pnpm run bench:write
```