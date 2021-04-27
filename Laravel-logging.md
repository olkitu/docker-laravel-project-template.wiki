On Docker environment you should always log to stdout or stderr. It's recommend set `LOG_CHANNEL` environment variable to stderr and let Docker handle logging.

```
LOG_CHANNEL=stderr
```

You can view then logs with `docker-compose logs` command on locally or use `docker logs [CONTAINER_ID]`

Check more information in [Laravel](https://laravel.com/docs/8.x/logging) and [Docker](https://docs.docker.com/engine/reference/commandline/logs/) documentation.