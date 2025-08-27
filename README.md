# Grafana Dashboard – Namespace-Based Metrics

This repository contains a **Grafana dashboard** in JSON format.  
The dashboard is designed to visualize and monitor metrics across multiple **Kubernetes namespaces**.

## 📂 Repository Contents

- `dashboard.json` – The exported Grafana dashboard definition.

## 🎯 Features

- **Namespace Templating** – Easily switch between different namespaces using a dropdown.  
- **Multiple Metrics Panels** – Visualizations for CPU, memory, network, pods restarts, pods running.  
- **Dynamic Filtering** – Queries automatically adapt to the selected namespace.  
- **Ready-to-Import** – Works out-of-the-box once imported into Grafana.

## 🚀 Usage

1. Open your Grafana instance.
2. Go to **Dashboards → Import**.
3. Upload the `dashboard.json` file (or paste its content).
4. Update the Variable "Namespaces" with values fitting to your namespaces.
5. Start exploring metrics by selecting a namespace from the dropdown.
