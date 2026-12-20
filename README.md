# Hi, I'm Bala Narasimha Rao 👋

### Python & .NET Developer | Open Source Maintainer

I build backend applications, asynchronous APIs and
developer tools. I'm interested in caching technologies,
software automation and agentic AI.

- 🔭 Currently maintaining FastAPI Cache Toolkit
- 🌱 Exploring distributed caching and agentic AI
- 💻 Working with Python, C#, .NET and FastAPI
- 🤝 Open to collaboration and community contributions
- 📍 Based in India

---

## 🛠️ Technology Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Valkey](https://img.shields.io/badge/Valkey-006B8F?style=for-the-badge)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

---

## 🚀 Featured Open Source Project

### FastAPI Cache Toolkit

An asynchronous Python caching library for FastAPI
service functions with Redis, Valkey and in-memory support.

[![PyPI](https://img.shields.io/pypi/v/fastapi-cache-toolkit?include_prereleases)](https://pypi.org/project/fastapi-cache-toolkit/)
[![Tests](https://github.com/balanarasimharao/fastapi-cache-toolkit/actions/workflows/tests.yml/badge.svg)](https://github.com/balanarasimharao/fastapi-cache-toolkit/actions)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](https://github.com/balanarasimharao/fastapi-cache-toolkit/blob/main/LICENSE)

#### Features

- Asynchronous caching decorators
- Redis and Valkey integration
- In-memory LRU caching
- Configurable TTL expiration
- Custom cache keys and invalidation
- Cache hit and miss statistics
- Automated testing with GitHub Actions

#### Installation

```bash
pip install fastapi-cache-toolkit==0.1.0a1
```

#### Quick Example

```python
from fastapi_cache_toolkit import Cache

cache = Cache()

@cache(ttl=60)
async def get_product(product_id: int):
    return {"id": product_id, "price": 100}
```

**Current status:** Early alpha release.

[GitHub Repository](https://github.com/balanarasimharao/fastapi-cache-toolkit)
· [PyPI Package](https://pypi.org/project/fastapi-cache-toolkit/)
· [Documentation](https://github.com/balanarasimharao/fastapi-cache-toolkit/blob/main/docs/usage.md)
· [Report Issues](https://github.com/balanarasimharao/fastapi-cache-toolkit/issues)

---

## 🎯 Current Development Interests

- Backend API development
- Distributed caching
- Developer productivity tools
- Agentic AI and automation
- Open-source Python packages
- Continuous integration and delivery

---

## 🤝 Open Source Collaboration

I welcome bug reports, feature suggestions, documentation
improvements and pull requests.

Feel free to explore my repositories and contribute.

---

### Thanks for visiting my profile!
