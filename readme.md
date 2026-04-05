📈 Skyline Visualizer (DAA Project)
📌 Overview

Skyline Visualizer is an interactive web-based project that demonstrates the Skyline Problem, a classic problem in Design and Analysis of Algorithms (DAA). The project visually shows how a skyline is formed from a set of buildings using the sweep line algorithm.

It allows users to add buildings dynamically, adjust their dimensions, and observe how the skyline evolves through animation.

🚀 Features
➕ Add multiple buildings dynamically
🎛 Adjust building parameters using sliders:
Left coordinate (L)
Right coordinate (R)
Height (H)
🎲 Generate random buildings
▶️ Animated skyline generation
⏱ Adjustable animation speed
🧹 Clear canvas option
📊 Live display of skyline output
🎨 Modern responsive UI with dark theme
🧠 Algorithm Explanation

The Skyline Problem is solved using the Sweep Line Algorithm:

Each building is converted into two events:
Start point → (-height)
End point → (height)
All events are sorted based on x-coordinate.
A dynamic structure is maintained to track active building heights.
The maximum height is updated as we sweep from left to right.
Whenever the maximum height changes, a key point of the skyline is recorded.
⏱ Complexity Analysis
Time Complexity: O(n log n)
Space Complexity: O(n)
🛠 Tech Stack
HTML5
CSS3
JavaScript (Vanilla JS)
Canvas API for visualization
📂 Project Structure
skyline-visualizer/
│── index.html
│── README.md
▶️ How to Run
Clone the repository:
git clone https://github.com/your-username/skyline-visualizer.git
Navigate to the project directory:
cd skyline-visualizer
Open the project:
Double-click index.html
OR
Open with any web browser
🎯 Usage Instructions
Use the sliders to modify building dimensions
Click ➕ Add to insert new buildings
Click 🎲 Random to generate random test cases
Click ▶ Generate to compute and visualize the skyline
Adjust the speed slider to control animation speed
Click 🧹 Clear to reset the canvas
📸 Output Preview

(Add screenshots of your UI and animation here after uploading)

💡 Learning Outcomes
Understanding of sweep line technique
Event-based problem solving
Visualization of algorithms
DOM manipulation and Canvas rendering
Building interactive UI using JavaScript
🔮 Future Enhancements
Implement Max Heap for optimal performance
Add step-by-step algorithm tracing
Highlight active buildings during animation
Convert into a React-based application
Add comparison between brute force and optimal approaches
Improve animation smoothness and transitions
👩‍💻 Author

Vandana R
B.Tech CSE (AI & Full Stack Development)

📄 License

This project is intended for educational purposes and is open for learning and academic use.