# The Agentic Email Crew

The Agentic Email Crew is a multi AI agent solution to reading and processig 100s of daily emails from microsoft outlook inbox, ingesting them as a daily batch of 250+ emails, transforming them into a structured JSON archive, deduplicating + clustering them into semantic topics, analyzing each topic for context, sentiment and urgency, and finally generating two variations of executive summaries and interactive visual mindmaps — all grouped differently for different reader needs.

### Agentic Email Crew Strategy

![Strategy Diagram](./docs/diagrams/aec-strategy.png)

### Agentic Email Crew Workflow

![Strategy Diagram](./docs/diagrams/aec-workflow.png)

### Agentic Email Crew Architecture

![Strategy Diagram](./docs/diagrams/aec-architecture.png)

## Project Structure

Below workspace follows a microservices-style architecture for email automation and processing.

- **[react-shell/](./react-shell/README.md)**: The main microfrontend host (Shell) that federates other UIs.
- **[email-reader-ui/](./email-reader-ui/README.md)**: A React-based microfrontend for interacting with the email service.
- **[email-reader-service/](./email-reader-service/README.md)**: A FastAPI microservice for fetching and archiving emails via REST API.
- **[email-reader-console/](./email-reader-console/README.md)**: The original console-based email fetcher script.

## Getting Started

1.  **Environment Setup**: Each service may require its own `.env` file for credentials. Refer to the specific service folders for details.
2.  **Orchestration**: The entire suite can be managed using Docker Compose from this root directory.

```bash
# Start all services
docker compose up --build -d

# Start a specific service
docker compose up --build -d email-reader-service
```

## Documentation
Please navigate to the respective folders to read detailed instructions on how to use and test each microservice/component.
