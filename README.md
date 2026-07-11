# i2i-Academy-IntroductionToContainerization

## Theoretical Knowledge
- What is containerization, and why do we need to containerize applications?
Containerization is a technology that packages an application along with all its required code, libraries, and dependencies into an isolated bundle. We need it because it ensures that applications run identically and seamlessly across any environment, eliminating the notorious "it works on my machine but not on the server" problem.

- What are some different containerization technologies and their trade-offs?
Alongside Docker, which is the most widely used, there are alternative containerization technologies like Podman and LXC. While Docker offers massive community support and ease of use, Podman provides a significant security advantage by running rootless, though Docker still leads in terms of ecosystem maturity.

- How and where is containerization highly beneficial in real-world scenarios?
In real-world scenarios, containerization is highly beneficial in large-scale, microservice-based systems like e-commerce or banking, where it enables servers to automatically scale up or down within seconds based on instant traffic demands.

## Local Environment Setup & Deployment

This project demonstrates a basic containerization workflow by deploying a static HTML page using Docker Compose and the official Nginx image. It serves a custom academy greeting message on a local port, simulating a real-world web server deployment in a local environment.

### How to Run:

1. Open your terminal in the project directory.

2. Run "docker-compose up -d" to start the server in the background.

3. Visit http://localhost:8080 in your browser to verify the deployment.

4. Run "docker-compose down" to stop the container when finished.

![Browser Output](./introductiontocontainerization-output.png) 