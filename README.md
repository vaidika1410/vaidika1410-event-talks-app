# Tech Talks Today

A single-page website for a technical event that displays a schedule of talks and allows users to filter them by category.

## Features

-   Displays a schedule of tech talks with details like title, speakers, description, and category.
-   Dynamically calculates and displays the schedule with talk times, including breaks.
-   Allows users to filter talks by category using a search bar.
-   Built with a simple Node.js backend and a vanilla JavaScript frontend.

## Getting Started

These instructions will get you a copy of the project up and running on your local machine for development and testing purposes.

### Prerequisites

You need to have [Node.js](https://nodejs.org/) and [npm](https://www.npmjs.com/) installed on your machine.

### Installing and Running

1.  Clone the repository:
    ```bash
    git clone https://github.com/vaidika1410/vaidika1410-event-talks-app.git
    ```
2.  Navigate to the `tech-event-website` directory:
    ```bash
    cd tech-event-website
    ```
3.  Install the dependencies (although there are none for this project, it's a good practice):
    ```bash
    npm install
    ```
4.  Start the server:
    ```bash
    npm start
    ```
5.  Open your browser and visit [http://localhost:3000](http://localhost:3000) to see the application in action.

## Data Format

The talk data is stored in `tech-event-website/data/talks.json` and served via the `/api/talks` endpoint. Each talk object in the JSON array has the following structure:

```json
{
  "title": "The Future of Artificial Intelligence",
  "speakers": ["Dr. Evelyn Reed"],
  "category": ["AI", "Machine Learning"],
  "duration": 60,
  "description": "A deep dive into the future of AI and its impact on society."
}
```
