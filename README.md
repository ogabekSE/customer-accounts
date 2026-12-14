# Customer Accounts Microservice

[![Build Status](https://github.com/ogabekSE/customer-accounts/actions/workflows/ci-build.yaml/badge.svg)](https://github.com/ogabekSE/customer-accounts/actions/workflows/ci-build.yaml)

## Project Overview

Customer Accounts is a RESTful microservice that provides account management functionality.

## Features

- Create a new account
- List all accounts
- Read an account by ID
- Update an existing account
- Delete an account
- Automated testing
- Continuous Integration using GitHub Actions
- Docker containerization
- Kubernetes deployment

## Technology Stack

- Python
- Flask
- REST API
- Nose tests
- Flake8
- Pylint
- Docker
- Kubernetes
- Tekton
- GitHub Actions

## Project Structure

```text
customer-accounts/
├── .github/
├── .tekton/
├── deploy/
├── service/
├── tests/
├── Dockerfile
├── README.md
└── setup.cfg
```

## Installation

Clone the repository:

```bash
git clone https://github.com/ogabekSE/customer-accounts.git
cd customer-accounts
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Running Tests

```bash
nosetests
```

## Author

Ogabek Mullaboyev
