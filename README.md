# Email-Writer-AI-Based

This project leverages AI to generate structured and context-aware email content for professional, academic, and personal communication. It assists users in drafting clear, properly formatted emails with appropriate tone and language.

## Tech Stack

**Languages**

- Java

**Frameworks, libraries and tools**

- Tailwind CSS Vite plugin
- React
- React DOM
- Tailwind CSS
- Vite
- Spring Boot Web
- Spring Security
- Spring Validation
- Spring Boot Actuator

## Features

- Leverages AI to generate structured and context‑aware email content for professional, academic, and personal communication.  
- Assists users in drafting clear, properly formatted emails with appropriate tone and language.  
- Includes an **Email Writer Assistant** for targeted writing tasks.  
- Provides a **Job Application Tracker** to help manage job applications.  

## Project Structure

- `Job-Application/` – frontend tracker (e.g., Job-Application-Tracker(Frontend)).  
- `WebPilotAI/` – backend Java Spring Boot application.  
- `email-writer/` – AI writer assistant component.  
- `images/` – supporting images and assets.  

## Getting Started

- Follow the minimal setup template to obtain a React project with Vite and Hot Module Replacement (HMR).  
- Configure ESLint or Oxlint rules as described in the respective README sections.  
- Use the sample **bank statement email** for initial testing.  

## Installation

- Install dependencies from `package.json` (frontend) and `pom.xml` (backend).  
- Define environment variables `GEMINI_URL` and `GEMINI_KEY` in `application.properties`.  

## Configuration

- Environment variables: `GEMINI_URL` and `GEMINI_KEY` set in the backend properties file.  
- Linting/formatting extensions:  
  - Oxlint rules – see *Expanding the Oxlint configuration* in `WebPilotAI/frontend/README.md`.  
  - ESLint rules – see *Expanding the ESLint configuration* in `email-writer/Email-writer-AI(Frontend)/README.md`.  

## Deployment

- Build container image using `WebPilotAI/backend/Dockerfile`.  
- Orchestrate services with `WebPilotAI/docker-compose.yml`.  

## License

- MIT (see `LICENSE`).  

## Architecture

- **Backend (WebPilotAI)**: Java Spring Boot agent handling authentication via GEMINI, security, data persistence (JPA), and WebSocket support.  
- **Frontend (email-writer/Email-writer-AI)**: React application created with Vite, Tailwind CSS, Framer Motion, Lucide icons, and ESLint/Oxlint for code quality.  
- **AI Component (Email Writer Assistant)**: Uses GEMINI API keys (`GEMINI_URL`, `GEMINI_KEY`) to generate structured, context‑aware emails.
