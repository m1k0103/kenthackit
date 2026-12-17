# KentHackIt 2026

A collaborative software project developed as part of the KentHackIt 2026 hackathon.

## About

KentHackIt is a hackathon project developed collaboratively, combining software development and hardware integration to create a practical technical solution.

The project uses a combination of Python and JavaScript, with HTML and CSS for its web interface. It also incorporates Raspberry Pi hardware, bringing together software and physical computing.

This repository contains the source code for the project, including its frontend, backend and hardware-related components.

## Technologies

| Technology | Purpose |
|---|---|
| Python | Backend development and hardware integration |
| JavaScript | Frontend functionality |
| HTML | Web application structure |
| CSS | Interface styling |
| Raspberry Pi | Hardware integration |

## Project Structure

The repository is organised into separate components to keep the application maintainable and development organised.

```text
kenthackit/
├── frontend/       # Frontend application
├── backend/        # Backend application
├── raspberry-pi/   # Hardware integration (if applicable)
└── README.md
```

*Note: Adjust the directory names above to match the actual repository structure.*

## Features

- **Web-based interface:** A frontend developed using HTML, CSS and JavaScript.
- **Backend functionality:** Python-based application logic.
- **Hardware integration:** Raspberry Pi integration to connect software functionality with physical hardware.
- **Modular structure:** Separate frontend and backend components.

*See the project demonstration and source code for the implemented functionality.*

## Architecture

The project is divided into distinct components:

1. **Frontend:** Provides the user-facing interface and handles user interaction.
2. **Backend:** Handles application logic and communication with other components.
3. **Hardware:** Raspberry Pi integration connects the application to physical hardware.

The components work together to provide the overall application functionality.

## Getting Started

### Prerequisites

Before running the project, ensure you have the relevant dependencies installed:

- Python 3
- Node.js and npm (if required by the frontend)
- Git
- Raspberry Pi hardware (if required for hardware-specific functionality)

### Installation

Clone the repository:

```bash
git clone https://github.com/m1k0103/kenthackit.git
cd kenthackit
```

Install the backend dependencies:

```bash
cd backend
pip install -r requirements.txt
```

Install frontend dependencies if applicable:

```bash
cd ../frontend
npm install
```

### Running the Project

Follow the setup instructions for the individual components.

**Backend:**

```bash
cd backend
python main.py
```

**Frontend:**

```bash
cd frontend
npm start
```

*The commands above are examples and should be adjusted to match the actual project entry points and configuration.*

## Development

This project was developed as part of KentHackIt 2026, providing practical experience in:

- Collaborative software development.
- Full-stack application development.
- Python and JavaScript programming.
- Hardware and software integration.
- Problem-solving under hackathon time constraints.

## Contributors

Developed collaboratively as part of KentHackIt 2026.

## Licence

No licence has currently been specified. All rights reserved unless a licence is added to this repository.
