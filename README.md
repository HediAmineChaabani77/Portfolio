# Running Your Portfolio

## Option 1: Run Locally on WSL (Quickest)

Since you have Python installed in WSL, you can start a simple HTTP server instantly.

1.  Open your WSL terminal in the project directory:
    ```bash
    cd /mnt/c/Users/MSI/Documents/portofolio
    ```
2.  Run the Python HTTP server:
    ```bash
    python3 -m http.server 8080
    ```
3.  Open your browser and go to: `http://localhost:8080`

## Option 2: Dockerize and Run

I have created a `Dockerfile` for you. Here is how to build and run it.

1.  **Build the Docker Image**:
    ```bash
    docker build -t my-portfolio .
    ```

2.  **Run the Container**:
    ```bash
    docker run -d -p 8080:80 --name portfolio-container my-portfolio
    ```

3.  **Access the Website**:
    Open your browser and go to: `http://localhost:8080`

4.  **Stop the Container**:
    ```bash
    docker stop portfolio-container
    ```

5.  **Remove the Container**:
    ```bash
    docker rm portfolio-container
    ```
