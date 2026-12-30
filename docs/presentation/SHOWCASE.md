<p align="center"><img src="images/banner-en.png" alt="vCWAF middleware for Traefik"></p>

# vCWAF middleware for Traefik: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

Traefik middleware that blocks requests flagged by HiTechCloud vCWAF.

Download: [PowerPoint](traefik-hitechcloud-vcwaf-en.pptx) · [PDF](traefik-hitechcloud-vcwaf-en.pdf)

## Protection as one more middleware

| Before | With this project |
| --- | --- |
| A WAF needs its own proxy next to Traefik | It is a middleware in the Traefik you already run |
| All sites get the same treatment | Attach it only to the routers that need it |
| Rolling out a plugin means building Traefik | Traefik downloads the plugin at start-up |

## How the middleware works

<img src="images/features-en.png" alt="Check per request; JSON block page; Connection pool; Site stays up">

## Router to service

<img src="images/flow-en.png" alt="Router → Plugin → Verdict → Service">

## In this repository

| Part | What it does |
| --- | --- |
| hitechcloud-vcwaf.go | The middleware: settings, detection call, block answer |
| .traefik.yml | Plugin manifest read by Traefik |
| vendor/ | Vendored t1k-go, required by the Traefik plugin system |

## Enable it

1. Make the detector listen on TCP port 8000
2. Declare the plugin in the static configuration, restart Traefik
3. Create the middleware with the detector address
4. Add the middleware to one router and test it

```bash
# static configuration
experimental: {plugins: {hitechcloud-vcwaf: {version: v1.0.0,
  moduleName: github.com/hitechcloudvn/traefik-hitechcloud-vcwaf
}}}

# dynamic configuration
http:
  middlewares:
    waf:
      plugin:
        hitechcloud-vcwaf:
          addr: detector:8000
```

## Behaviour to plan for

- **Fails open.** When the detector is unreachable, requests are not checked but still pass
- **Restart required.** Traefik loads plugins only at start-up
- **Protect port 8000.** The detector port has no login, keep it on an internal network

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](traefik-hitechcloud-vcwaf-en.pdf)
