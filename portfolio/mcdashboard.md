---
layout: portfolio.njk
title: "MCDashboard"
logo: /portfolio/mcdashboard/logo.svg
thumbnail: /portfolio/mcdashboard/logo.svg
thumbnail_padding: true
website: https://mcdashboard.org
start: 2026-11-01
ongoing: true
type: job
cv: true
role: Lead Developer
excerpt: "MCDashboard is a complete mobile monitoring platform for Minecraft servers, combining a server plugin, a web portal and native Android and iOS apps with live dashboards, maps, charts and home-screen widgets."
images:
- url: ./dashboard-modern.webp
  alt: MCDashboard mobile dashboard in the Modern style
- url: ./dashboard-minecraft.webp
  alt: MCDashboard operator dashboard in the Minecraft style
- url: ./world-map.webp
  alt: MCDashboard live world map on mobile
---
MCDashboard is a complete monitoring and dashboard ecosystem for Minecraft servers. It combines a server plugin, a subscription and management portal, and native Android and iOS applications in one product.

The server component publishes an operator-approved allowlist of values from PlaceholderAPI. Players and staff pair their devices with a short-lived code, after which the mobile app turns those values into live dashboards, maps, charts and historical views. Dashboards can be published centrally or customised per user, with multiple visual styles and configurable home-screen widgets.

The project also covers the supporting infrastructure around the application: secure device pairing and revocation, public and licensed API tiers, server and network support, subscriptions, multi-user organisations, notifications and a deployment portal.

It is built as a monorepo spanning the Spigot/Paper and proxy plugins, a shared protocol package, the Capacitor-based mobile application and a TypeScript web portal. More information, installation instructions and application screenshots are available on the [MCDashboard website](https://mcdashboard.org).
