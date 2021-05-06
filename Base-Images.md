This project have automatically builded base images. These images will be updated every week.

## Tags and links to Dockerfile

Nginx:

* [`8.0`, `8`, `latest`](https://github.com/olkitu/docker-laravel-project-template/blob/main/Dockerfile.8.0.image)
* [`7.4`, `7`](https://github.com/olkitu/docker-laravel-project-template/blob/main/Dockerfile.7.4.image)

Apache:

* [`8.0-apache`, `8-apache`, `apache`](https://github.com/olkitu/docker-laravel-project-template/blob/main/Dockerfile.8.0-apache.image)
* [`7.4-apache`, `7-apache`](https://github.com/olkitu/docker-laravel-project-template/blob/main/Dockerfile.7.4-apache.image)

## Switch base images

You can switch easily between images to change in [`Dockerfile`](https://github.com/olkitu/docker-laravel-project-template/blob/main/Dockerfile) and [`Dockerfile.dev`](https://github.com/olkitu/docker-laravel-project-template/blob/main/Dockerfile.dev) the `FROM` tag to correspond tags. 

Example Apache 7.4:

```Dockerfile
FROM olkitu/docker-laravel-project-template:7.4-apache
```

And then locally rebuild and start again

```
docker-compose build
docker-compose up -d
```

## Customize Base images

If your project need additional PHP-packages to be installed, install add these to your custom `Dockerfile` and `Dockerfile.dev`. Don't change and PR your own customization to our main repository. If you prefer having own template image, free to make own and push it to Dockerhub and use it instead. 