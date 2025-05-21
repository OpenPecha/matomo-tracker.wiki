# Matomo Tracker (React) – Comprehensive Developer Guide

## Introduction

`@datapunt/matomo-tracker-react` is a React integration for Matomo (formerly Piwik) analytics, allowing you to track page views, events, and more in React and Next.js applications without directly using the Matomo `_paq` global queue. It provides a convenient context provider and hooks to interact with Matomo’s JavaScript Tracker API in a React-friendly way. This guide serves as a complete onboarding and best-practice reference for using the library, mapping each feature from Matomo’s JavaScript Tracking Guide to its usage in the React package.

**Prerequisites:** You need access to a Matomo server (self-hosted or Matomo Cloud) and a Site ID for your application. Ensure you have the Matomo server’s URL and the numeric site ID before proceeding.

## Installation and Setup

**Install the package:** Add the Matomo Tracker React package to your project via npm or yarn:

```bash
npm install @datapunt/matomo-tracker-react
```

This will also install its peer dependency `@datapunt/matomo-tracker-js` (the underlying JavaScript tracker library). After installation, you can initialize a Matomo instance and configure it with your Matomo details.