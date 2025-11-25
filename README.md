# **Optimizing Public Transport Delays Using Genetic Algorithm**

This project applies a **Genetic Algorithm (GA)** to minimize delays in a public transport network by modeling it as a weighted directed graph and identifying the most time-efficient route.

Developed for the *Massively Parallel Stochastic Optimization & Artificial Evolution* course at **UFAZ**.

---

## **Project Overview**

Public transport systems frequently experience delays caused by weather, traffic, and city events.
This project uses real-world delay data to:

* Model the transport system using a **directed graph (NetworkX)**
* Assign edge weights based on **delay, congestion, and seasonal factors**
* Apply a **Genetic Algorithm** to optimize routes and reduce total travel cost

---

## **Genetic Algorithm Workflow**

1. Initialize a population of random routes  
2. Evaluate each route using a total travel cost function  
3. Select the best-performing routes  
4. Apply crossover to combine parent routes  
5. Apply mutation to introduce route variations  
6. Iterate over multiple generations to converge to an optimal solution  

---

## **Results**

* Total route cost significantly reduced after optimization  
* Cost decreased consistently across generations  
* Final route efficiently connects major stations with minimal delay  

---

## **Files**

* `Public_Transport_Optimization_GA.ipynb` — full implementation  
* *(Dataset not included in this repository)*  

---

## **Dataset**

This project uses a public transport delay dataset from Kaggle.  
Dataset link: *[https://www.kaggle.com/datasets/khushikyad001/public-transport-delays-with-weather-and-events]*  

Dataset is not included due to size limitations.

---
