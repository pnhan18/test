# e-book

**E-Book** is an online reading platform built with **NestJS**, designed to provide a smooth and immersive reading experience.
Users can browse a library of digital books, customize reading settings, bookmark pages, and continue reading across devices — all directly in their browser without installing additional apps.

# Getting Started

Quick instructions to get the project running on your local machine.

## Prerequisites

Before you begin, make sure you have installed:
- **Docker and Docker Compose** 
- **Git**

## Installation

  1. Clone the repository:
    
```bash
$ git clone https://github.com/pnhan18/ebook_backend.git

$ cd ebook_backend
```

  2. Set up environment variables:

   > Copy the environment template and fill in the required values.

```bash
$ cp .env.example .env
```

  3. Build docker images:

```bash
$ docker compose up --build
```

  4. Run app:

```bash
$ docker compose up
```

  5. Open new terminal and run commands below:

```bash
$ docker compose exec app sh -
```

  6. Check app is running:

> Once the container is running successfully, you can verify the service is up by visiting the following URL  
> *(The port should match the value you set in your `.env` file)*

```
http://localhost:3000/ping
```

  7. Stop the application:

```bash
$ docker compose down
```
