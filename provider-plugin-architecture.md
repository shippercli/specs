---
description: "How provider packages advertise plugin metadata, expose provider mappings, and are discovered by the Shipper CLI."
---

# Spec: Provider Plugin Architecture

**Issue:** MAR-49
**Date:** 2026-05-10
**Status:** Implemented

## Overview

Shipper uses a plugin architecture for deployment providers. Providers are separate Composer packages that implement the `ShipperPluginInterface`. The core CLI discovers and loads providers at runtime.

## Plugin Interface

```php
interface ShipperPluginInterface
{
    /**
     * Map provider names to their implementation classes.
     *
     * @return array<string, class-string<DeploymentProviderInterface>>
     */
    public function providers(): array;
}
```

The original design also proposed command registration, boot hooks and a provider service provider. The released contracts do not include them.

## Discovery

The CLI finds installed Composer packages with type `shipper-plugin` and loads the plugin class named in `extra.shipper-plugin`. The provider names returned by `providers()` are the valid keys under `providers` in `shipper.yml`.

## Packages

| Package | Repository | Purpose |
|--------|------------|---------|
| `shippercli/contracts` | github.com/shippercli/contracts | Interfaces and contracts |
| `shippercli/provider-ploi` | github.com/shippercli/provider-ploi | Ploi provider implementation |
| `shippercli/provider-forge` | github.com/shippercli/provider-forge | Forge provider implementation |
| `shippercli/provider-cpanel` | github.com/shippercli/provider-cpanel | cPanel provider implementation |
| `shippercli/provider-easypanel` | github.com/shippercli/provider-easypanel | EasyPanel provider implementation |

## Configuration

Providers are configured in `shipper.yml`:

```yaml
providers:
  ploi:
    api_key: "${PLOI_API_KEY}"
    server_id: "105556"
```

Each provider package registers itself through its plugin class.
