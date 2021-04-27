To use this container on orchestrated environment (example Docker Swarm or Kubernetes) it's recommend use Redis for caching and session storage. Then you can deploy multiple Laravel instances same time.

## Local development

On local development, add redis to `docker-compose.yml`

```yml
redis:
  image: redis
```

And then configure environment variables

```
REDIS_HOST=redis

SESSION_DRIVER=redis
CACHE_DRIVER=redis
```