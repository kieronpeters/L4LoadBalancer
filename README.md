# L4LoadBalancer

A C#/.NET load-balancing project that distributes incoming API requests across multiple backend server instances.

The project demonstrates backend service routing, server health monitoring, request authentication and round-robin load distribution.

## Overview

L4LoadBalancer provides a central API endpoint that routes incoming requests to available backend server instances.

Rather than allowing clients to communicate directly with backend servers, requests pass through the load balancer. The load balancer manages the authentication header required by backend instances and distributes requests between healthy servers.

The system periodically checks backend availability and automatically updates its list of available servers.

## Architecture

The solution consists of two main components:

### LoadBalancer
- Receives incoming API requests.
- Maintains a list of backend server instances.
- Distributes requests using round-robin routing.
- Performs periodic health checks.
- Adds or removes servers based on their availability.
- Supplies the required authentication header when communicating with backend instances.
- Provides administrative endpoints for monitoring server status.

### SimpleBackendServer
- Runs as an independent API server instance.
- Requires an authentication header for incoming requests.
- Tracks the number of connections received.
- Exposes endpoints for connection statistics and server status.

Multiple backend instances can run simultaneously on different ports.

## Key Features

- Round-robin request distribution.
- Multiple backend server instances.
- Periodic health checks every five seconds.
- Automatic server availability management.
- Header-based authentication between services.
- Connection tracking per backend instance.
- Administrative monitoring endpoints.
- Independent backend service instances.

## Technologies

- C#
- .NET
- ASP.NET Core Web API
- HTTP APIs
- REST
- Header-based authentication
- Multi-instance backend architecture

## Getting Started

### Prerequisites

- .NET SDK
- Git
- Postman or another HTTP client

### 1. Start the backend servers

From the project root, execute:

```bat
servers.bat
```

This starts three backend instances:

| Instance | Port |
|---|---|
| Backend 1 | 9001 |
| Backend 2 | 9002 |
| Backend 3 | 9003 |

The batch file can be modified to start additional instances.

### 2. Start the load balancer

Navigate to the `LoadBalancer` directory and run:

```bash
dotnet run 9001 9002 9003 --urls=https://localhost:1001
```

The load balancer will start on port 1001 and connect to the configured backend instances.

## API Endpoints

### Load Balancer

| Endpoint | Description |
|---|---|
| `/admin/status` | Returns the current backend server status and connection information. |
| `/admin/connect` | Returns connection information for the selected backend instance. |

Example:

```http
GET https://localhost:1001/admin/status
GET https://localhost:1001/admin/connect
```

### Backend Servers

| Endpoint | Description |
|---|---|
| `/connect` | Returns the backend instance name and connection count. |
| `/status` | Returns backend server status information. |

Example:

```http
GET https://localhost:9001/connect
GET https://localhost:9001/status
```

Repeat against ports 9002 and 9003 to inspect the other instances.

### Authentication

Backend instances require the following request header:

```http
X-LB-SECRET: my-secret
```

The load balancer supplies this header when communicating with backend servers.

For direct testing of backend endpoints, include the header in Postman.

The example secret is for local demonstration only. A production implementation should use securely managed secrets.

## Monitoring

The administrative status endpoint provides an overview of connected backend instances, including their availability and connection counts.

This makes it possible to observe how requests are distributed across the available servers.

## Project Objectives

This project explores several backend engineering concepts:

- Load balancing and request distribution.
- Service availability and health monitoring.
- API authentication.
- Multi-instance application architecture.
- HTTP request routing.
- Backend service communication.
- Operational monitoring.

## Future Improvements

Potential areas for further development include:

- Configurable load-balancing strategies.
- More advanced health-check mechanisms.
- Structured logging and metrics.
- Improved configuration and secret management.
- Automated integration and performance testing.
- Containerised deployment.
