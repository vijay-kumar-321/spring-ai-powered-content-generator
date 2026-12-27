# Spring AI Powered Content Generator

A full-stack AI-powered application built using **Java, Spring Boot, Spring AI, OpenAI, and React.js**. This application demonstrates the integration of Generative AI capabilities into a modern web application.

## 🚀 Features

### 1. AI Chat Assistant
- Interact with AI using natural language prompts.
- Generate intelligent responses using OpenAI.
- Supports customized AI model options.

### 2. AI Image Generator
- Generate images from text prompts.
- Customize image quality, dimensions, and number of images.
- Display generated images in the React interface.

### 3. AI Recipe Generator
- Generate recipes based on available ingredients.
- Specify preferred cuisine types.
- Include dietary restrictions.
- Receive detailed recipes with ingredients and cooking instructions.

## 🛠️ Technologies Used

**Backend:**
- Java 17
- Spring Boot 3.3.2
- Spring AI
- OpenAI API
- Spring Web
- Maven

**Frontend:**
- React.js 18
- JavaScript
- HTML5
- CSS3

## 🏗️ Project Architecture

The application follows a client-server architecture.

```text
Spring-AI-Powered-Content-Generator
│
├── SpringAiDemo
│   └── src/main/java/com/ai/SpringAiDemo
│       ├── GenAIController.java
│       ├── ChatService.java
│       ├── ImageService.java
│       ├── RecipeService.java
│       ├── WebConfig.java
│       └── SpringAiDemoApplication.java
│
└── spring-ai-demo-react
    └── src
        ├── components
        │   ├── ChatComponent.js
        │   ├── ImageGenerator.js
        │   └── RecipeGenerator.js
        ├── App.js
        └── index.js
```

## ⚙️ Installation and Setup

### Prerequisites
- Java 17 or later
- Node.js and npm
- Maven
- OpenAI API Key

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/spring-ai-powered-content-generator.git
```

### 2. Configure the Backend

Navigate to the backend directory:

```bash
cd SpringAiDemo
```

Set your OpenAI API key as an environment variable:

```bash
export MY_APP_KEY="YOUR_OPENAI_API_KEY"
```

Run the Spring Boot application:

```bash
./mvnw spring-boot:run
```

Backend runs at:

```text
http://localhost:8080
```

### 3. Configure the Frontend

Open another terminal:

```bash
cd spring-ai-demo-react
```

Install dependencies:

```bash
npm install
```

Start the React application:

```bash
npm start
```

Frontend runs at:

```text
http://localhost:3000
```

## 🔗 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/ask-ai?prompt=` | Generate AI text responses |
| GET | `/ask-ai-options?prompt=` | Generate responses with customized model options |
| GET | `/generate-image?prompt=` | Generate AI images |
| GET | `/recipe-creator?ingredients=&cuisine=&dietaryRestriction=` | Generate AI-powered recipes |

## 🔄 Application Workflow

1. Users interact with the React frontend.
2. React sends HTTP requests to the Spring Boot backend.
3. Spring Boot controllers receive the requests.
4. Service classes process the requests using Spring AI.
5. Spring AI communicates with OpenAI models.
6. Generated responses, images, or recipes are returned to the frontend.
7. React displays the generated results.

## 🔐 Configuration

The OpenAI API key is configured through an environment variable:

```properties
spring.ai.openai.api-key=${MY_APP_KEY}
```

Never commit your actual API key or other sensitive credentials to GitHub.

## 🎯 Learning Outcomes

- Integrating Spring AI with Spring Boot.
- Connecting OpenAI models with Java applications.
- Building REST APIs for Generative AI applications.
- Implementing AI-powered text and image generation.
- Integrating React.js with Spring Boot.
- Working with prompt engineering and AI responses.

## 👨‍💻 Author

**Vijay Kumar**

GitHub: https://github.com/vijay-kumar-321

---

⭐ If you find this project useful, consider giving it a star!
