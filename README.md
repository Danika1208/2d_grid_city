[ReadMe.txt](https://github.com/user-attachments/files/22545383/ReadMe.txt)
# 🚚 Autonomous Delivery Agent

*An intelligent package delivery system that navigates through a simulated city grid*

## 📖 Project Overview

This project implements an autonomous delivery agent that smartly navigates a 2D grid city to deliver packages efficiently. The agent uses various AI search algorithms to find optimal paths while avoiding obstacles and adapting to changing conditions like traffic.

**Course**: CSA2001 - Fundamentals of AI and ML Project Based Learning  
**Project Type**: Individual/Group Assignment  
**Difficulty Level**: Intermediate

## ✨ What Makes This Special?

Imagine you're a delivery driver in a city where:
- 🏗️ Some roads are blocked (static obstacles)
- 🚧 Certain areas are harder to drive through (different terrain costs)
- 🚗 Other vehicles are moving around (dynamic obstacles)
- ⏱️ You need to be efficient with time and fuel

This project solves exactly that problem using artificial intelligence!

## 🧩 What's Inside?

### Core Components:

| Component | Purpose | Real-world Equivalent |
|-----------|---------|----------------------|
| **Grid Environment** | Simulates the city map | Google Maps for our agent |
| **Search Algorithms** | Finds optimal paths | The agent's "brain" |
| **Delivery Agent** | Executes the delivery | The delivery driver |
| **Dynamic Replanning** | Adapts to changes | GPS rerouting when roads close |

### Algorithms Implemented:

1. **BFS (Breadth-First Search)** - Explores all directions equally
   - *Think of it as: "Let me check every possible route systematically"*

2. **Uniform-Cost Search** - Finds the cheapest path regardless of distance
   - *Think of it as: "I want the route that saves the most fuel, even if it's longer"*

3. **A* Search** - Smart search using distance estimates
   - *Think of it as: "I'll head generally toward the destination while avoiding expensive roads"*

4. **Hill Climbing with Random Restarts** - Adapts when obstacles appear
   - *Think of it as: "Oops, road closed! Let me quickly find a detour"*

## 🚀 Quick Start Guide

### Prerequisites

Make sure you have Python installed (version 3.7 or higher):
```bash
python --version


The City Grid Explained:
Our city is divided into cells, each with different properties:

Cell Type	Cost	What It Means
Road	1	Normal driving
Grass	2	Like driving on a rough path
Mud	3	Very slow movement
Obstacle	∞	Can't pass through
How the Algorithms Think:
BFS: "I'll explore equally in all directions until I find the destination"

Good for: Guaranteed shortest path (in steps)

Drawback: Can be slow on large maps

UCS: "I'll always take the cheapest road available, even if it seems longer"

Good for: Finding most fuel-efficient routes

Drawback: Might explore unnecessary areas

A*: "I'll head toward the destination while avoiding expensive roads"

Good for: Best balance of speed and efficiency

Drawback: Needs a good "guess" about direction

📊 Expected Results & Analysis
When you run the comparison, you'll typically see:

Scenario	Best Algorithm	Why?
Small maps	BFS or A*	All algorithms work well on small spaces
Large maps	A*	Smart direction guessing saves time
Cost-sensitive	UCS	Always finds the cheapest route
Dynamic obstacles	A* + Replanning	Adapts quickly to changes
