<p align="center"><img src="docs/presentation/images/banner-en.png" alt="vCWAF middleware for Traefik: Traefik middleware that blocks requests flagged by HiTechCloud vCWAF"></p>

# vCWAF middleware for Traefik

**English** · [Tiếng Việt](README.vi.md)

This Traefik plugin sends each request on a router to the [HiTechCloud vCWAF](https://github.com/hitechcloudvn/HiTechCloud_vCWAF) detector. Attacks are answered with the status code from the detector and a JSON body with the event ID, clean requests continue to the service.

**Showcase**: [features, flow, components](docs/presentation/SHOWCASE.md) · **Overview deck**: [PowerPoint](docs/presentation/traefik-hitechcloud-vcwaf-en.pptx), [PDF](docs/presentation/traefik-hitechcloud-vcwaf-en.pdf)

<p align="center"><img src="docs/presentation/images/features-en.png" alt="How the middleware works: Check per request; JSON block page; Connection pool; Site stays up"></p>

## How it works

<p align="center"><img src="docs/presentation/images/flow-en.png" alt="Router → Plugin → Verdict → Service"></p>

## HiTechCloud vCWAF Prepare
The detection engine of HiTechCloud vCWAF provides services by default via Unix socket. We need to modify it to use TCP, so it can be called by the t1k plugin.

1.Navigate to the configuration directory of the HiTechCloud vCWAF detection engine:
```shell
cd /data/hitechcloud-vcwaf/resources/detector/
```
2.Open the `detector.yml` file in a text editor. Modify the bind configuration from Unix socket to TCP by adding the following settings:
```yaml
bind_addr: 0.0.0.0
listen_port: 8000
```
These configuration values will override the default settings in the container, making the HiTechCloud vCWAF engine listen on port 8000.

3.Next, map the container's port 8000 to the host machine. First, navigate to the HiTechCloud vCWAF installation directory:
```shell
cd /data/hitechcloud-vcwaf
```

4.Open the compose.yaml file in a text editor and add the ports field to the detector container to expose port 8000:
```yaml
...
detect:
  ports:
    - 8000:8000
...
```

5.Save the changes and restart HiTechCloud vCWAF with the following commands:
```shell
docker-compose down
docker-compose up -d
```
This will apply the changes and activate the new configuration.

## Plugin Usage

For a plugin to be active for a given Traefik instance, it must be declared in the static configuration.

Plugins are parsed and loaded exclusively during startup, which allows Traefik to check the integrity of the code and catch errors early on.
If an error occurs during loading, the plugin is disabled.

For security reasons, it is not possible to start a new plugin or modify an existing one while Traefik is running.

Once loaded, middleware plugins behave exactly like statically compiled middlewares.
Their instantiation and behavior are driven by the dynamic configuration.

Plugin dependencies must be [vendored](https://golang.org/ref/mod#vendoring) for each plugin.
Vendored packages should be included in the plugin's GitHub repository. ([Go modules](https://blog.golang.org/using-go-modules) are not supported.)

### Configuration

For each plugin, the Traefik static configuration must define the module name (as is usual for Go packages).

The following declaration (given here in YAML) defines a plugin:

```yaml
# Static configuration

experimental:
  plugins:
    hitechcloud-vcwaf:
      moduleName: github.com/hitechcloudvn/traefik-hitechcloud-vcwaf
      version: v1.0.0
```

Here is an example of a file provider dynamic configuration (given here in YAML), where the interesting part is the `http.middlewares` section:

```yaml
# Dynamic configuration

http:
  routers:
    my-router:
      rule: host(`demo.localhost`)
      service: service-foo
      entryPoints:
        - web
      middlewares:
        - hitechcloud-vcwaf

  services:
   service-foo:
      loadBalancer:
        servers:
          - url: http://127.0.0.1:5000
  
  middlewares:
    hitechcloud-vcwaf:
      plugin:
        hitechcloud-vcwaf:
          addr: hitechcloud-vcwaf-detector.hitechcloud-vcwaf:8000 # HiTechCloud vCWAF detection engine address
```

## Project documents

[Security policy](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Support](SUPPORT.md)
