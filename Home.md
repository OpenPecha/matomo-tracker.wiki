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

### Creating a Matomo Tracker Instance

Before tracking anything, create a Matomo tracker instance using `createInstance` and wrap your app with the `MatomoProvider` context. Typically, you’ll do this in your application’s entry point (e.g. in **index.js** for CRA or **\_app.jsx** for Next.js):

```jsx
import { MatomoProvider, createInstance } from '@datapunt/matomo-tracker-react';

const instance = createInstance({
  urlBase: 'https://MATOMO.example.com/',   // Your Matomo server URL (base URL)
  siteId: 3,                                // Your Matomo site ID (required)
  userId: 'USER_12345',                     // Optional: unique user ID to identify this user:contentReference[oaicite:0]{index=0}
  trackerUrl: 'https://MATOMO.example.com/matomo.php', // Optional: endpoint for tracking requests (defaults to `${urlBase}matomo.php`)
  srcUrl: 'https://MATOMO.example.com/matomo.js',      // Optional: URL of Matomo JS (defaults to `${urlBase}matomo.js`)
  disabled: false,                         // Optional: if true, completely disables tracking (default false):contentReference[oaicite:1]{index=1}
  heartBeat: { active: true, seconds: 10 },// Optional: enable heartbeat ping every 10s to track visit duration (default active, 15s):contentReference[oaicite:2]{index=2}:contentReference[oaicite:3]{index=3}
  linkTracking: false,                     // Optional: enable automatic link click tracking (default true; we set false for SPA—explained later):contentReference[oaicite:4]{index=4}
  configurations: {                        // Optional: additional Matomo configuration settings:contentReference[oaicite:5]{index=5}
    disableCookies: true,    // e.g. do not use cookies for tracking (visitor will not be tracked via cookies):contentReference[oaicite:6]{index=6}
    setSecureCookie: true,   // e.g. if using HTTPS, set Matomo cookies as secure
    setRequestMethod: 'POST' // e.g. send tracking data via POST requests instead of GET:contentReference[oaicite:7]{index=7}
    // ...any other Matomo tracker config function and value
  }
});
 
ReactDOM.render(
  <MatomoProvider value={instance}>
    <App /> {/* Your root component */}
  </MatomoProvider>,
  document.getElementById('root')
);
```

**Configuration options explained:**

* **urlBase (string)** – **Required.** The base URL of your Matomo server (protocol and domain, ending with a slash). The tracker will load `matomo.js` from here and send data to `matomo.php` by default. For example, if your tracking code provided by Matomo shows `var u="https://yourdomain.matomo.cloud/";` then use that as `urlBase`.
* **siteId (number)** – **Required.** The ID of the website/app in Matomo for which data will be recorded. This must match the site you configured in Matomo.
* **userId (string)** – *Optional.* If you have a logged-in user or a unique identifier for a user, you can set it here to tie analytics to that user. It corresponds to Matomo’s *User ID* feature. If provided at initialization, the tracker will call Matomo’s `setUserId` internally. You can also set or change the user ID later (explained in the **User Identification** section).
* **trackerUrl (string)** – *Optional.* The full URL to the Matomo HTTP tracking endpoint. Defaults to `urlBase + "matomo.php"`. Some Matomo setups use a custom path (like `piwik.php` or `tracking.php`); if so, specify it here.
* **srcUrl (string)** – *Optional.* The URL to the Matomo JavaScript file. Defaults to `urlBase + "matomo.js"`. If your Matomo JS is hosted on a different CDN or path, you can override this.
* **disabled (boolean)** – *Optional.* Default false. If set to true, **all tracking calls become no-ops** – essentially pausing or disabling analytics. Use this if you want to programmatically disable tracking (for example, if a user opts out of analytics).
* **heartBeat (object)** – *Optional.* Configures Matomo’s heartbeat (ping) to more accurately measure time on page. By default, heartbeat is **enabled** with a 15-second interval. You can set `heartBeat.active` to false to disable it, or adjust `heartBeat.seconds` to change the interval. When active, Matomo will send periodic “heartbeat” pings as long as the page is open and in focus, which helps Matomo record how long a user actually stays on the page. This improves accuracy of “Time on page” and “Visit duration” metrics.
* **linkTracking (boolean)** – *Optional.* Default true. If true, the Matomo script will automatically track clicks on **outbound links and downloadable files** as events (Matomo calls this “enableLinkTracking”) once the script loads. In single-page applications (SPAs), however, Matomo’s default link tracking can be flaky, so you might disable it (set to false) and use the React package’s own method `enableLinkTracking()` for better control (discussed in **Link Tracking** below).
* **configurations (object)** – *Optional.* An object of additional low-level Matomo tracker configurations to be set. This is a flexible way to call any Matomo tracker API setup functions. Each key should correspond to a Matomo tracker function name, and the value is the argument to pass (or `true/false` for toggles). In the example above, we include:

  * `disableCookies: true` – Instructs Matomo **not to use any cookies** for this tracker. This is useful for privacy compliance (Matomo will still track visits, but each visit will be treated as new since no persistent cookie ID).
  * `setSecureCookie: true` – Instructs Matomo to set the tracking cookie with the Secure flag (only if cookies are used and the site is HTTPS).
  * `setRequestMethod: 'POST'` – Instructs Matomo to send tracking requests via HTTP POST instead of GET. Using POST can overcome URL length limitations and may improve privacy (query params aren’t exposed).
  * *Other Matomo config options:* You can include any other supported Matomo initialization call here. For example, `setDocumentTitle`, `setDomains` (to set cross-domain tracking domains), `enableCrossDomainLinking`, `requireConsent`, `requireCookieConsent`, etc., as needed. (See **Consent Management** for using consent-related configurations.)

When you call `createInstance(...)`, it internally creates a new `MatomoTracker` from the core JS library with these options. This will inject the Matomo script (`matomo.js`) into the page and apply all configurations. Ensure this code runs **in the browser** (client-side) – avoid calling it during server-side rendering. In a Next.js app, you might guard this with a `typeof window !== 'undefined'` check or initialize inside a `useEffect` to prevent SSR issues (since `document` is not available on the server).

### Integrating with React (Provider and Hook)

After creating the instance, wrap your application with `<MatomoProvider>` and pass the instance via the `value` prop. This makes the Matomo tracker available to all components down the tree via React Context:

```jsx
// In your top-level component (e.g., Next.js _app.js or App.js)
import { MatomoProvider, createInstance } from '@datapunt/matomo-tracker-react';

const matomoInstance = createInstance({ /* ...options as above... */ });

function App({ Component, pageProps }) {
  return (
    <MatomoProvider value={matomoInstance}>
      <Component {...pageProps} />
    </MatomoProvider>
  );
}
```

For Next.js specifically, placing this in `_app.js` (or `_app.tsx`) ensures all pages are wrapped with the provider. If using Next 13 with the App Router, you can wrap your root layout component with `MatomoProvider`. Just be careful to only call `createInstance` on the client side. If needed, you can import and use Next’s dynamic import with `ssr: false` for the part that initializes Matomo, or simply ensure `createInstance` is not executed during server render.

Inside your React components, use the `useMatomo()` hook to access tracking functions. The hook returns an object with multiple methods you can call to interact with Matomo. For example:

```jsx
import { useMatomo } from '@datapunt/matomo-tracker-react';

function MyComponent() {
  const { trackPageView, trackEvent, trackSiteSearch, enableLinkTracking, pushInstruction } = useMatomo();
  
  // ...use these methods as needed...
}
```

All components within the `<MatomoProvider>` can use this hook. If you call `useMatomo()` outside of a provider, it will return `undefined` or throw an error – so make sure the provider is up the component tree.

## Page View Tracking

Page views are a fundamental metric – Matomo records a page view whenever a user loads or navigates to a new page in your app. With `@datapunt/matomo-tracker-react`, you manually trigger page view tracking using the `trackPageView` function from the hook.

### Tracking Initial and Subsequent Page Views

When your app first loads or when the user navigates to a new page (in a single-page app context), call `trackPageView()` to record the page view. For example, in a React component that represents a page, you might do:

```jsx
import { useMatomo } from '@datapunt/matomo-tracker-react';

function DashboardPage() {
  const { trackPageView } = useMatomo();
  React.useEffect(() => {
    // Track a page view when this page component mounts
    trackPageView();
  }, [trackPageView]);
  
  return <h1>Dashboard</h1>;
}
```

By default, calling `trackPageView()` with no arguments will send the current document title and URL to Matomo. The Matomo tracker uses `document.title` and `window.location.href` under the hood in this case. This is equivalent to Matomo’s JavaScript `_paq.push(['trackPageView'])` call which automatically picks up the current page’s title and URL.

In traditional (multi-page) web apps, Matomo’s tracking script triggers a page view on each page load automatically. However, in a React/Next single-page application, **navigation between pages or routes does not reload the script**, so you must call `trackPageView()` on each route change or page transition.

**Next.js Example:** In Next.js, you can centrally handle this in `_app.js` by listening to route change events:

```jsx
import { useRouter } from 'next/router';
import { useMatomo } from '@datapunt/matomo-tracker-react';

function MyApp({ Component, pageProps }) {
  const { trackPageView } = useMatomo();
  const router = useRouter();

  React.useEffect(() => {
    // Track page view on the first load
    trackPageView();

    // Track page views on route changes
    const handleRouteChange = () => trackPageView();
    router.events.on('routeChangeComplete', handleRouteChange);
    return () => {
      router.events.off('routeChangeComplete', handleRouteChange);
    };
  }, [trackPageView, router.events]);

  return <Component {...pageProps} />;
}
```

In this example, we trigger a page view when the app first mounts and on every route change. This ensures Matomo logs a new page view for each virtual page in the SPA. (If you prefer, you could also call `trackPageView()` in each page component’s effect as shown earlier, but a central approach helps avoid missing any navigations.)

**Note:** The library does not automatically track page views for you upon initialization. You are responsible for calling `trackPageView()` at appropriate times. This design gives you control, for example to wait until certain data is loaded or to set custom dimensions before tracking.

### Custom Page View Details

`trackPageView` can accept an optional parameter object to override or augment what is sent to Matomo. Use this if you want to set a custom page title, track a virtual URL, or attach custom dimensions for that page view. For example:

```jsx
trackPageView({
  documentTitle: 'My Custom Page Title',   // override the document.title
  href: 'https://example.com/app/dashboard', // send a custom URL instead of current location
  customDimensions: [
    { id: 1, value: 'Member' }            // send a custom dimension (e.g., visitor type)
  ]
});
```

In this call, we provide a specific title and URL to Matomo instead of the defaults. We also send a **Custom Dimension** (with Dimension ID 1 set to “Member”) along with the page view. Matomo allows tagging visits or actions with custom dimensions for analysis (covered more in **Custom Dimensions** section).

If you don’t provide `documentTitle` or `href`, the tracker will use the current page’s title and URL. You might use these options in scenarios like tracking a virtual page that doesn’t correspond 1:1 with the URL in the address bar or to mask some URL details.

Matomo’s own JS API for a custom page view would involve calling `setDocumentTitle` or `setCustomUrl` before `trackPageView`. The React library’s `trackPageView({ documentTitle, href })` is a convenient mapping to those: it will internally push those values to Matomo and then record the page view in one step.

### Single-Page Application Considerations

For SPAs, Matomo also provides a function `_paq.push(['setCustomUrl', …])` to update the URL for subsequent hits and `trackPageView` calls, and an `_paq.push(['setDocumentTitle', …])` for the title. The React tracker handles this for you when you pass `href` or `documentTitle` in the `trackPageView` options.

If your app dynamically changes the document title (e.g., via React Helmet or Next’s Head component) after `trackPageView` was called, consider calling `trackPageView` *after* the title is updated or explicitly pass the title string as shown.

**Performance note:** `trackPageView` triggers an immediate network request to your Matomo server. These requests are asynchronous (non-blocking). If `heartBeat` is enabled, subsequent ping requests will also occur in the background. Ensure that your Matomo server URL is correct and reachable (especially in development or staging environments) to avoid console errors for failed requests.

## Event Tracking

Events in Matomo are user interactions or occurrences on the page that you want to track, beyond simple page loads. Common examples include tracking clicks on particular buttons, video plays, form submissions, or any action users take. Matomo events have a **Category**, **Action**, an optional **Name (label)**, and an optional numeric **Value**.

With this library, you use the `trackEvent` function from `useMatomo` to send events. This corresponds to the Matomo JS call `_paq.push(['trackEvent', category, action, name, value])` but is available as a friendly function.

### Sending an Event

To track an event, call `trackEvent({ ... })` with an object specifying at least `category` and `action`:

```jsx
const { trackEvent } = useMatomo();

<button onClick={() => {
  // Track an "Add to Cart" button click event
  trackEvent({ 
    category: 'Ecommerce', 
    action: 'Add to Cart', 
    name: 'Product XYZ',    // optional label, e.g. product name
    value: 49.99            // optional value, e.g. price
  });
}}>
  Add to Cart
</button>
```

In this example, when the button is clicked we send an event with:

* **Category:** “Ecommerce” – a high-level category for the event (think of it as grouping events).
* **Action:** “Add to Cart” – the type of interaction.
* **Name (label):** “Product XYZ” – further detail (could be the item name or ID; this field is optional).
* **Value:** 49.99 – a numeric value associated with the event (optional). This could be a price, a score, or any numerical metric relevant to the event.

All these properties will be sent to Matomo’s event tracking system. In Matomo’s interface, you will see events organized by Category and Action, and you can drill down into names and values. This mapping in the React API is straightforward: the object keys correspond to Matomo’s expected parameters (category → event category, action → event action, etc.).

Just like page views, you can also pass `documentTitle`, `href`, or `customDimensions` in the event object if you need to override the context for that event. For instance, if an event occurs in a modal and you prefer to log a different page name for it, you could do `trackEvent({ category: 'Modal', action: 'Submit', documentTitle: 'Special Modal Page' })`. However, in most cases this isn’t necessary – you can rely on the normal page context.

Matomo’s guide recommends using a consistent naming scheme for categories and actions (e.g., “Video” as category and “Play”, “Pause” as actions, or “Button” as category and “Click - \[ButtonName]” as action, etc.) for meaningful reporting. Plan your categories/actions taxonomy ahead for easier analysis.

### Automatically Binding Event Listeners (Alternate Method)

If you prefer not to manually call `trackEvent` in your code (for example, to avoid peppering tracking calls throughout your React components), the underlying library provides a utility to auto-bind events to elements using data attributes. This is less common in React (since we typically attach event handlers in JSX), but it’s supported.

The `trackEvents()` function from the hook will scan the DOM for elements with `data-matomo-*` attributes and bind them to track events. For instance, you could have:

```jsx
// In a React component's render:
<button 
  data-matomo-event="click"
  data-matomo-category="UI"
  data-matomo-action="Nav Tab"
  data-matomo-name="Settings Tab"
>
  Settings
</button>
```

Then, if you call `trackEvents()` once (e.g., after your components mount), clicking that button will automatically send an event with category “UI”, action “Nav Tab”, name “Settings Tab”. The library uses these `data-matomo-*` attributes to build an event object.

**Usage:** You might call `trackEvents()` in a `useEffect` in your main App component or a layout component so it attaches listeners after each page load:

```jsx
const { trackEvents } = useMatomo();
React.useEffect(() => {
  trackEvents(); // this will bind any data-matomo-event elements currently in the DOM
}, [trackEvents]);
```

As your app changes the DOM, you may need to call `trackEvents()` again if new elements with `data-matomo` attributes appear. One approach is to call it on each route change. This mechanism is somewhat similar to Matomo’s out-of-the-box content tracking or the legacy approach of inline event handlers, but it can help separate tracking data from logic. That said, in React apps it’s often simpler to just call `trackEvent` directly as needed.

### Tracking Events vs. Goals

Matomo distinguishes **Events** from **Goal conversions**. Events are arbitrary interactions (as above), whereas Goals are typically predefined conversions (like “User Signed Up” or “Order Completed”) configured in Matomo. You can trigger a goal via the API as well (which we’ll cover in **Goal Tracking**), but it’s worth planning whether a particular interaction should be a Matomo Goal (with conversion rate metrics) or just an Event. Often, you’ll use events for granular actions, and configure some goals to count key actions (which might also be triggered manually).

Now that we’ve covered events, let’s explore other tracking capabilities: site search, goals, and e-commerce.

## Site Search Tracking

If your application has a search feature (e.g., users can search within your site/app), Matomo can track what users search for, how many results were returned, etc. Site Search analytics can reveal popular search terms and content gaps.

Using this library, you can send a site search record via the `trackSiteSearch` function from `useMatomo`. This corresponds to Matomo’s `_paq.push(['trackSiteSearch', keyword, category, resultsCount])` call.

### Tracking a Search Query

Call `trackSiteSearch({ ... })` when a user performs a search. For example, if you have a search box component:

```jsx
const { trackSiteSearch } = useMatomo();

function onSearchSubmit(query, resultsCount) {
  trackSiteSearch({
    keyword: query,           // the search term the user entered (required)
    category: 'Products',     // category of search (optional, if you classify searches)
    count: resultsCount       // number of results returned (optional) 
  });
}
```

In this example, if a user searches for “laptop” in the “Products” section and we found 12 results, we would call `trackSiteSearch({ keyword: 'laptop', category: 'Products', count: 12 })`. This will send the search keyword to Matomo, and Matomo will log a site search event with that term, category, and result count.

* **keyword:** (string) the search query – this is the only required field. Matomo will report on the most frequent keywords.
* **category:** (string, optional) a category or context for the search. You can use this if your site has different search scopes (e.g., “Help docs” vs “Products” as separate search contexts). It’s okay to leave it undefined if not applicable.
* **count:** (number, optional) the number of results returned by the search. This helps identify searches that returned zero results (which could indicate content gaps). Use an integer or 0. If omitted, Matomo will assume it’s unknown.

Like other tracking calls, you may also include `documentTitle`, `href`, or `customDimensions` if you want to override or add context. For example, you might want to set a custom page title like “Search results for X” when tracking the search. You could do:

```js
trackSiteSearch({
  keyword: query,
  category: 'HelpCenter',
  count: results,
  documentTitle: `Search: ${query}`
});
```

However, if your search results is a distinct page in your app, you might instead call `trackPageView` for the results page. There are a couple of ways to handle search tracking and page views: you could fire a page view for the results page (to track it as a page) and then a site search for the query. Matomo will not double-count them; it will record a page view and also note that a search happened with that query.

**Best practice:** Use `trackSiteSearch` whenever a user triggers a search *regardless of navigation*. If your search results is just a dynamic component on the same page, then `trackSiteSearch` alone is sufficient (no new page view). If your search results is a new route/page, you can do both a `trackPageView` for the page and a `trackSiteSearch` for the query.

Matomo’s reporting will show search keywords and how many results they got, how many searches had no results, etc., as long as you provide the `keyword` and `count` values. The React library’s method covers this fully.

## Goal Tracking (Manual Goal Conversions)

Matomo Goals are defined conversions or success events (like a signup completion, purchase, or any KPI) that you configure in Matomo’s settings. While many goals can be tracked automatically by URL (e.g., “thank-you” page visited), you may need to trigger a goal programmatically in some cases – for example, if the conversion doesn’t correspond to a page view.

To trigger a goal via the React tracker, use the `pushInstruction` method to call Matomo’s native `trackGoal` API. The `useMatomo` hook’s `pushInstruction` function lets you send arbitrary commands to the underlying Matomo tracker (it’s essentially a wrapper to push into the `_paq` array).

### Triggering a Goal Conversion

To record a goal, you need the Goal ID (as configured in Matomo) and optionally a revenue amount. Suppose you have a goal ID 5 for “Newsletter Sign-Up” and you want to mark it when the user subscribes:

```jsx
const { pushInstruction } = useMatomo();

// ... after successful newsletter sign-up:
pushInstruction('trackGoal', 5);
```

This will log a conversion for goal ID 5. If the goal has a revenue, or you want to pass a monetary value, you can include it as a second parameter:

```jsx
pushInstruction('trackGoal', 5, 10.00);
```

The above would record a conversion for goal 5 with a revenue of 10.00 (perhaps representing \$10 earned). Matomo’s UI will then count this conversion and attribute the revenue to it.

You might call this in a form submission handler, or after an AJAX call confirms success, etc. It’s up to you to ensure this code only runs when the goal condition is truly met (since Matomo will count it as a conversion each time it’s called).

**Note:** Unlike events, goals must be pre-defined in Matomo (with an ID). Ensure you’ve created the goal in Matomo’s administration interface and note the numeric ID assigned to it.

The React library does not have a dedicated `trackGoal` function, but using `pushInstruction` is the recommended approach to access any Matomo API not directly exposed. This is exactly equivalent to doing `_paq.push(['trackGoal', 5, 10.00])` in plain JavaScript.

## E-commerce Tracking

Matomo provides robust e-commerce analytics to track product views, cart updates, and orders. If you run an online store or have e-commerce-like interactions, you can use Matomo’s e-commerce tracking functions to capture detailed data (product names, SKUs, cart values, order revenue, etc.). The `@datapunt/matomo-tracker-react` package doesn’t have high-level e-commerce methods, but you can call all e-commerce tracking APIs via `pushInstruction` on the underlying tracker.

Matomo’s JavaScript tracker offers these key e-commerce functions:

* `addEcommerceItem(productSKU, productName, productCategory, price, quantity)` – Add or update a product in the “cart” (an in-memory cart representation in the tracker). You can call this multiple times for multiple products.
* `trackEcommerceCartUpdate(grandTotal)` – Record an update of the cart’s total value (but not a purchase). This logs a “Cart Update” in Matomo (useful to measure abandoned carts).
* `trackEcommerceOrder(orderId, grandTotal, subTotal, tax, shipping, discount)` – Record a completed purchase (order). This should include a unique order ID and the order revenue details. It will also automatically clear the cart of items in the tracker after logging.

Using `pushInstruction`, you can invoke each of these. Here’s how you might integrate e-commerce tracking in a React context:

### Product View (Optional)

While Matomo can track product page views simply as page views (perhaps with a custom dimension or category for product ID), Matomo also has a method `setEcommerceView` for tagging page views with product details. The React library doesn’t wrap this, but you could do:

```jsx
pushInstruction('setEcommerceView', 'SKU123', 'Product XYZ', ['Category1','Category2'], 49.99);
trackPageView();  // then send the page view with these product details attached
```

The above would inform Matomo that the current page is a product with SKU “SKU123”, name “Product XYZ”, categories, and price 49.99, and then track a page view for it. This is how you log **product impression or detail view**. (This is advanced usage; alternatively, you might use a custom dimension to label page views with a product ID.)

### Add to Cart

When a user adds a product to their cart, call `addEcommerceItem` followed by `trackEcommerceCartUpdate`:

```jsx
// User adds 2 units of SKU123 (Product XYZ) priced 49.99 each to the cart
pushInstruction('addEcommerceItem', 'SKU123', 'Product XYZ', 'Category1', 49.99, 2);

// Now update the cart total (say the cart total is $99.98 after adding):
pushInstruction('trackEcommerceCartUpdate', 99.98);
```

The first call tells Matomo’s tracker to register that the cart contains 2 of “SKU123” etc. The second call logs a cart update event with the total value. If the user continues shopping and adds more items, you would call `addEcommerceItem` for those items and then `trackEcommerceCartUpdate` with the new total each time the cart changes.

Matomo will track the last cart total it received and can compute metrics like abandoned cart value.

### Order Completion (Purchase)

When the user completes a purchase (e.g., on the order confirmation page or after payment), call all `addEcommerceItem` for each product in the order (if not already called) and then `trackEcommerceOrder`:

```jsx
// Assume the cart has two items (SKU123 and SKU456) that we already added via addEcommerceItem.
// Now record the purchase:
pushInstruction('trackEcommerceOrder', 'ORDER_1001', 119.98, 99.98, 15.00, 5.00, 0.00);
```

Parameters for `trackEcommerceOrder` are: `orderId`, `grandTotal`, `subTotal`, `tax`, `shipping`, `discount`. In this example:

* Order ID = “ORDER\_1001”
* Grand Total = 119.98 (the total amount the customer paid)
* Subtotal = 99.98 (maybe the sum of product prices)
* Tax = 15.00
* Shipping = 5.00
* Discount = 0.00 (no discount applied)

Matomo will log an Ecommerce Order with those details and the items (from previous `addEcommerceItem` calls). After this call, Matomo internally clears the cart of items for this tracker session (ready for a new order).

It’s crucial that the `orderId` is unique for each transaction (Matomo will ignore duplicate order IDs to prevent double-counting). Also ensure you call `addEcommerceItem` for all items *before* `trackEcommerceOrder`. If your app navigates to a “Thank You” page, you might re-add the items on that page (or carry them in state) before calling the order track.

**Note:** The React package doesn’t hold any state about products itself; it simply forwards these instructions to Matomo’s in-memory tracking. So you need to manage passing the correct values (from your app state or store). It may be wise to only trigger these calls after confirming the actions (e.g., after a server confirms an order, etc.) to avoid tracking canceled transactions.

By leveraging `pushInstruction`, you have access to the full Matomo e-commerce tracking API. Matomo’s documentation provides more details on interpreting these in reports (product reports, sales, conversion rates, etc.), but the implementation shown covers the essentials of integration.

## Custom Dimensions and Custom Variables

Matomo allows you to attach additional metadata to visits or actions via **Custom Dimensions** and the older **Custom Variables**. These are powerful for segmenting data (for example, tagging a user as “Pro” vs “Free” plan, or labeling a page view with a content type).

**Custom Dimensions** in Matomo are defined in the Matomo UI (each gets an ID and a scope: “Visit” or “Action”). A visit-scope dimension might be something like “User Type” that stays constant throughout the visit; an action-scope dimension might be “Page Type” for each page view.

**Custom Variables** are an older feature (key-value pairs with an index 1-5 for visit scope, and also possible for page scope). They are more limited and largely superseded by custom dimensions, but you may encounter them.

The React tracker library provides built-in support for custom dimensions via the `customDimensions` array in the tracking calls, and you can use `pushInstruction` for custom variables or any dimension setup.

### Using Custom Dimensions

If you have set up custom dimensions in Matomo (for example, Dimension ID 1 = “Member Type”), you can include them when tracking page views, events, etc. As shown earlier, you can pass `customDimensions: [ { id: X, value: 'SomeValue' } ]` in the options object for `trackPageView`, `trackEvent`, `trackSiteSearch`, and `trackLink`. Each entry in the array should have an `id` (the dimension ID from Matomo) and a `value` (the string or number you want to record for that dimension).

**Example:** Suppose Dimension 1 = “User Type” (visit scope) and Dimension 2 = “Page Category” (action scope). You could do:

```jsx
trackPageView({
  customDimensions: [
    { id: 1, value: isLoggedIn ? 'LoggedIn' : 'Guest' },
    { id: 2, value: 'Dashboard' }
  ]
});
```

This would tag the page view with User Type (“LoggedIn” or “Guest”) and Page Category (“Dashboard”). Matomo will record those dimensions for that page view. If Dimension 1 is visit-scoped, the last value set (“LoggedIn”/“Guest”) will apply to the whole visit (or until changed).

Alternatively, for a visit-scoped dimension, you might want to set it once when the information becomes available (e.g., on login). You can use `pushInstruction('setCustomDimension', dimensionId, value)` to set a dimension globally for the tracker. For instance, after a user logs in:

```jsx
pushInstruction('setCustomDimension', 1, 'LoggedIn');
```

Once set, Matomo will associate dimension 1 = “LoggedIn” with all subsequent hits in this visit. If the user logs out, you could set it to “Guest” or use `pushInstruction('deleteCustomDimension', 1)` to clear it (Matomo provides a deletion API for custom dimensions at action scope; for visit scope, you might just reset or set a new value).

Keep in mind that custom dimension IDs and their meaning must match what’s configured in Matomo (under Administration > Measurable > Custom Dimensions). The React library doesn’t validate the IDs; it simply sends them along.

Matomo’s JavaScript tracking guide notes that you should call dimension-setting functions before tracking calls if you want them to apply to those calls. Using the object parameter as we did in `trackPageView({ customDimensions: [...] })` is a convenient way since it ensures the dimension is applied exactly to that one action.

### Using Custom Variables (if needed)

If you are using custom variables (perhaps for backward compatibility or because you’ve set some up in Matomo), you can set them via `pushInstruction` as well. Matomo’s API for custom variables is:

```js
_paq.push(['setCustomVariable', index, name, value, scope]);
```

The `index` is 1-5 for visit-scope variables (and similarly 1-5 for page-scope variables, though they occupy different storage). Scope is either “visit” or “page”.

With the React library, you could do:

```jsx
// Set a visit-scoped custom variable:
pushInstruction('setCustomVariable', 1, 'UserPlan', 'Pro', 'visit');

// Later, before a specific page view, set a page-scoped variable:
pushInstruction('setCustomVariable', 2, 'PageType', 'Documentation', 'page');
trackPageView();
```

However, note that Matomo’s user interface and new features emphasize custom dimensions. Custom variables still work, but if starting fresh, prefer custom dimensions (they are more flexible and support more than 5 slots). If you do use them, just remember to stick to at most 5 active variables per scope, and that setting a page variable must happen right before the page view tracking you want it to apply to.

### Retrieving or Reusing Dimensions/Variables

On the browser side, Matomo does allow reading custom variable values via `getCustomVariable` and similar, but this is rarely needed in tracking code. Typically, you set values and send them; analysis of those values happens in the Matomo reports.

## Outlink and Download Link Tracking

Matomo can automatically track when users click external links (outlinks) or download files (like PDF, DOCX, etc.) as events. By default, if `linkTracking` is true, the Matomo script will attach click handlers to links on page load and send events for:

* **Outlinks:** clicks on `<a>` tags that navigate to a different domain than your own site.
* **Downloads:** clicks on `<a>` tags that point to files with certain extensions (e.g., `.pdf`, `.doc`, `.exe`, etc.), even on your own domain.

However, as noted, the default automatic link tracking can be unreliable in Single Page Apps if the content changes without full page reload. It may not catch links that were added dynamically after initial load, for example. Also, in an environment without Server-Side Rendering (client-only render), some Matomo versions had issues with how link tracking initialized.

### Enabling Link Tracking in a React SPA

To ensure robust tracking of outbound link clicks in a React/Next app, the library provides an `enableLinkTracking()` method. This works by adding a global click listener that intercepts clicks on anchor (`<a>`) elements and manually triggers Matomo’s tracking for external links.

**Recommended approach:** Disable the built-in Matomo link tracking on initialization, and use `enableLinkTracking()` once your app has loaded. We did this in the earlier config by setting `linkTracking: false` in `createInstance`. Now, call `enableLinkTracking()` in a component that is mounted on every page (e.g., your main layout or App component):

```jsx
import { useMatomo } from '@datapunt/matomo-tracker-react';

function AppLayout({ children }) {
  const { enableLinkTracking } = useMatomo();
  React.useEffect(() => {
    enableLinkTracking();
  }, [enableLinkTracking]);

  return children; 
}
```

By calling it once on startup (or on each page mount), the library will attach a click event listener to the document. This listener will detect clicks on `<a>` tags. If the clicked link’s `href` leads to a different hostname than `window.location.hostname`, it triggers a Matomo `trackLink` call for that URL. In other words, it will send an event to Matomo for any **outbound link** click, recording it as an Outlink in Matomo’s “Outlinks” report.

We explicitly set `linkTracking: false` to prevent Matomo’s script from also adding its own handlers, avoiding double-counting or conflicts.

**Downloads:** The custom `enableLinkTracking()` implemented in this React library (as of version 0.5.1) focuses on external links (it checks if the clicked URL’s hostname is different from the current site’s). It does **not automatically catch download links on the same domain**. If you want to track downloads (files) on your site, you have a couple of options:

* Re-enable Matomo’s native link tracking for downloads only. (There isn’t a fine-grained toggle in this library, but if you left `linkTracking: true`, Matomo might catch downloads; however, it might also double-catch outlinks, so not ideal).
* Manually track downloads by calling `trackLink` when those links are clicked. You could attach an `onClick` handler in React that calls `trackLink({ href: fileUrl, linkType: 'download' })` for specific download links. `linkType` can be `'download'` or `'link'` (default). Matomo uses it to categorize the click appropriately.

The library’s `trackLink` method is available via the hook for manual usage. For example:

```jsx
const { trackLink } = useMatomo();

<a href="/files/Report.pdf" onClick={(e) => {
    e.preventDefault(); // prevent navigation if needed to track first
    trackLink({ href: `${window.location.origin}/files/Report.pdf`, linkType: 'download' });
    window.location.href = '/files/Report.pdf';
}}>
  Download Report
</a>
```

In practice, you might not need to wrap downloads like this unless you want to ensure the tracking happens before navigation. If `linkTracking` was true, Matomo’s script would automatically mark clicks on `.pdf` or other configured extensions as downloads. Since we turned it off, manual tracking as shown is a way to cover that gap for critical downloads.

For outlinks, our `enableLinkTracking()` call takes care of it globally. So any anchor link pointing to an external site will be tracked as an event with category “Outlink” and the URL as the action (this is how Matomo logs them).

**Summary:** In SPA setups, using `enableLinkTracking()` ensures outbound link clicks are caught reliably. Keep `linkTracking` false in config to avoid conflicts. For download links, consider manual tracking or leaving default tracking on if downloads are important and numerous.

## User Identification (User ID)

Tracking a user across visits and devices can be done via Matomo’s *User ID* feature. A User ID is an application-specific identifier (such as a username, email (hashed), or internal user ID) that you assign to Matomo’s tracker. With a consistent user ID, Matomo will link actions that have the same user ID, even if they happen on different devices or browsers (as long as you set the user ID in those contexts).

In `@datapunt/matomo-tracker-react`, you can set the User ID in two ways:

1. **At initialization:** Provide `userId` in the `createInstance` options (as we did in the example). This sets the user ID from the start for all tracking. Use this if you know the user’s ID at app load (for example, you have an auth token or cookie identifying them). Matomo will treat all hits in this session as belonging to that user. If the user ID was seen before, Matomo can join their histories (depending on your Matomo configuration for User ID).

2. **After initialization (dynamic):** If the user ID becomes known or changes later (e.g., user logs in or out), use the `pushInstruction` function to call Matomo’s `setUserId` or `resetUserId`.

**Setting User ID on login:** Suppose initially the user is anonymous (no userId). Once they log in and you obtain their unique ID:

```jsx
pushInstruction('setUserId', 'USER_12345');
```

This will set the user ID for the ongoing session/tracker to “USER\_12345”. All subsequent tracking calls will carry this ID. Matomo will merge the current visit with any existing visit by the same ID if appropriate, or mark this visitor with the ID.

**Resetting User ID on logout:** If the user logs out, you should clear the user ID so subsequent actions aren’t tied to the old identity. Matomo’s tracker provides a `resetUserId` method. You can call:

```jsx
pushInstruction('resetUserId');
```

This will remove the user ID and generate a new anonymous visitor ID for future hits. In practice, `resetUserId` ensures that a new visit will be started for the now-logged-out user (to avoid mixing data of different users in one visit) – the next action after resetting will be recorded as a new visitor in Matomo.

If you simply call `setUserId` with a different value (say a new user logs in), Matomo will also handle it (it will treat it as either continuation if the same user, or a new visit if different user, depending on timing). However, explicitly resetting on logout is a good practice to break the link.

**Anonymous visitors:** If `userId` is undefined, Matomo uses a random **Visitor ID** via cookies (if cookies enabled) or local storage or fingerprinting. That’s fine for anonymous tracking. Only set user IDs for known logged-in users, and keep them consistent (don’t change a user’s ID mid-session except for login/out transitions).

**Privacy considerations:** Make sure the User ID you use does **not contain personal data** (PII) in plain form, especially if subject to privacy regulations. Use a hashed or internal ID. Matomo’s docs also mention not to reuse an ID for different individuals, and ideally, the user ID should be stable for that user across devices (to truly get the benefit of cross-device tracking).

When analyzing data in Matomo, User ID will allow you to see unified visit logs. If a user first browses anonymously then logs in, Matomo by default will join the anonymous activity with the identified user’s profile (this behavior can be configured in Matomo). From a development perspective, just ensure you set the ID as soon as you can identify the user.

**To summarize:** Provide `userId` at init if possible; if not, use `setUserId` via `pushInstruction` later. Use `resetUserId` on logout. The React library’s support for user IDs maps directly to Matomo’s JavaScript API (`setUserId`) which we leverage via `pushInstruction`.

## Consent Management and Opt-Out

Depending on jurisdiction and user preferences, you might need to obtain consent before tracking or allow users to opt out of tracking. Matomo offers mechanisms to handle consent for tracking and for cookies separately. The React tracker doesn’t have specialized methods for consent, but you can use the configurations and `pushInstruction` to implement consent requirements.

### Requiring Consent Before Tracking

If you want to **hold off on any tracking until the user gives explicit consent**, you can use Matomo’s `requireConsent` feature. By calling `requireConsent`, the tracker will **suspend all tracking** – no data will be sent, and no cookies will be used – until consent is granted.

To use this in our setup, you have a couple of options:

* **Via configurations:** When creating the instance, include `requireConsent: true` in the `configurations` object. This will internally call Matomo’s `requireConsent()` on initialization. For example: `createInstance({ urlBase, siteId, configurations: { requireConsent: true, ... } })`. After this, the tracker will not send any data until told otherwise.
* **Via pushInstruction:** Alternatively, immediately after creating the instance (and before any track calls), do `pushInstruction('requireConsent')`. This achieves the same thing.

Once the user gives consent (say they accept your cookie/tracking banner), call:

```jsx
pushInstruction('setConsentGiven');
```

This tells Matomo that the user has consented, and it will “unlock” tracking. Any events/pageviews queued (Matomo queues them internally if `requireConsent` was active) will then be sent. Future tracking calls will go through as normal. You should call this only once per session when consent is granted. Matomo will remember it for the duration of the page view (it might set a cookie or memory flag to remember consent until the user withdraws).

If the user withdraws consent (say via a settings toggle), you can call:

```jsx
pushInstruction('forgetConsentGiven');
```

This will remove the consent flag and stop any further tracking. Matomo will also delete the visitor’s cookies (so you don’t keep identifying them). After calling this, tracking is suspended again until consent is given again.

**Important:** When `requireConsent` is used, make sure you do not call any tracking functions (pageView, events, etc.) *before* the user has consented. You might still call them in code, but Matomo will queue them and only send after `setConsentGiven`. If the user never consents and leaves, those hits are discarded. Structure your app’s logic such that you perhaps don’t even call trackPageView until consent (to avoid building up an unnecessary queue).

### Tracking Without Cookies Until Consent

There’s a slightly different mode: maybe you want to track page views immediately (for basic analytics) but not drop any cookies until the user consents to cookies. For this scenario, Matomo has `requireCookieConsent`. If you call `requireCookieConsent()`, Matomo will still send tracking data right away, but it will not use or set any cookies (no persistent visitor ID or session cookies). The effect is that those visits are treated as if every action is from a new visitor (since without cookies, Matomo can’t link them reliably). This can be useful to comply with cookie laws while still gathering anonymized usage data prior to consent.

To use this:

* Include `requireCookieConsent: true` in the `configurations` when creating the instance, or call `pushInstruction('requireCookieConsent')` early.
* Matomo will track without cookies. If the user then consents to cookies (maybe via a separate “accept cookies” button), call `pushInstruction('setCookieConsentGiven')`. Once that is called, Matomo will start using cookies (it may create a visitor cookie at that moment). You do not need to resend page views; cookies being set will ensure subsequent hits are tied to the now-established visitor ID.
* If the user later revokes cookie consent, call `pushInstruction('forgetCookieConsentGiven')`. Matomo will stop using cookies and delete any it had set for this site.

You can combine this approach with not requiring full tracking consent. For example, you might decide: we will track page views and events immediately (to have data), but we won’t use cookies unless user agrees. This way you still see aggregated data, but treat everyone as new visitors until consent.

### Opt-Out Support

Matomo also provides an *Opt-out* functionality, which typically is implemented via an iframe or a small script that sets a special opt-out cookie. If you want to give users an easy “Do Not Track me” option (beyond just cookie consent), you can use Matomo’s opt-out.

In code, you can call `pushInstruction('optUserOut')` to set the opt-out cookie. This will prevent Matomo from tracking that user on subsequent page loads (because the Matomo script will see the cookie and not send data). This is more of a permanent opt-out (until the user opts back in). If a user changes their mind, you can call `pushInstruction('forgetUserOptOut')` to remove the opt-out cookie, allowing tracking again.

Note that respecting the browser’s Do Not Track (DNT) setting is another consideration. Matomo by default can be configured to honor DNT (which would automatically not track those users). This is configured on the Matomo server side or via a setting; from the client side, one could also check `navigator.doNotTrack` and decide not to initialize Matomo at all or call `disableBrowserFeatureDetection` etc. The React library doesn’t handle this for you, so if DNT compliance is required, you should implement that logic (for example, if `navigator.doNotTrack === '1'`, maybe call `createInstance` with `disabled: true` or not at all).

### Putting It Together

A possible consent flow in a React app could be:

* Do not initialize Matomo at all until the user either consents or opts for limited tracking. (This is the most privacy-friendly but you lose initial page view if they eventually consent). *Or*,
* Initialize Matomo with `requireConsent: true` so it’s ready but silent. On page load, no tracking occurs. If user consents, call `setConsentGiven` and then maybe manually trigger a page view so that the current page is tracked at that moment. If they decline, you could leave it or call `forgetConsentGiven` (though without ever giving, there’s nothing to forget; `requireConsent` just stays in effect).
* Alternatively, init with `requireCookieConsent: true` (but not full consent). This will track hits but no cookies. If user never consents, you still got the hits (as new visits each). If user consents to cookies, call `setCookieConsentGiven`. You might also update the user ID at that point if you held off (since user ID might be considered personal).
* Provide an “opt-out” toggle that calls `optUserOut` or `forgetUserOptOut` accordingly. Matomo’s standard opt-out mechanism is often an iframe snippet you can embed (which the user can click to opt out/in). You could also wrap those calls in a React component toggle.

The specifics will depend on legal requirements. The key point is the React tracker can accommodate these needs through the `configurations` and `pushInstruction` interface, mirroring Matomo’s own JS API for consent.

## Additional Features and Considerations

### Tracking Internal Campaigns or Custom Referrers

If you need to mark up internal campaign parameters (like tracking marketing campaigns via URL query params), Matomo by default tracks `pk_campaign` and `pk_kwd` params from the URL. The React library doesn’t change this – if your links have those params, Matomo will capture them on page views. There are also lower-level APIs like `setCampaignNameKey` or `setReferrerUrl` which could be set via `configurations` if needed.

### Using Multiple Matomo Trackers

Sometimes, a page might send data to two different Matomo servers (or two sites on one server). Matomo’s JS allows having multiple trackers (`_paq.push(['addTracker', url, siteId])`). The `@datapunt/matomo-tracker-react` is primarily designed for a single tracker instance (one Matomo site). If you had a need for dual tracking, one approach would be to create two instances via `createInstance` (perhaps from two different Matomo domains), and possibly use two providers or simply call methods on one instance and then the other. This is an uncommon scenario, but know that the underlying `@datapunt/matomo-tracker-js` supports multiple trackers (you would have to use `pushInstruction('addTracker', ...)` to add the second one, then perhaps use `pushInstruction` with a tracker index parameter for subsequent calls). In general, if this is needed, careful testing is advised, as the React hook by default returns the primary instance.

### Performance

The library’s footprint is small (a few KB), and it loads the Matomo tracker script asynchronously. The tracking calls themselves are non-blocking. However, be mindful not to call tracking functions excessively in tight loops or high-frequency events as that could spam your Matomo server. For example, avoid calling `trackEvent` on every mouse movement or every second unless necessary. Use events for meaningful interactions. The heartbeat ping frequency (`heartBeat.seconds`) can be tuned if 15 seconds is too frequent or not frequent enough for your use case.

### Debugging Tips

* Check the browser developer console **Network** tab for requests to `matomo.php` (or `piwik.php`). When you call `trackPageView` or others, you should see a request being made with parameters like `idsite`, `action_name` (title), etc. If you don’t see any requests, ensure that tracking isn’t disabled (e.g., `disabled` flag off, or consent not blocking) and that your Matomo script was loaded.
* The library will throw warnings in the console if `useMatomo` is used outside a provider or if hooks are misused (e.g., calling in a class component without a hook – but then you’d use context consumer). An “Invalid Hook call” error likely means you used `useMatomo` incorrectly (e.g., not under provider).
* If events or page views aren’t showing up in Matomo, try calling `pushInstruction('enableLinkTracking')` in the console or ensure the Matomo script URL is correct. Also verify your siteId and URL – a common error is pointing to the wrong Matomo domain or siteId, causing data to not appear where expected.

### Differences from Native Matomo JS Tracking

To wrap up, it’s useful to highlight how using `@datapunt/matomo-tracker-react` differs from directly embedding Matomo’s JS snippet:

* **No global `_paq`:** You don’t interact with `_paq` array directly in your code. Instead, you use the provided methods (`trackPageView`, `trackEvent`, etc.) which internally push to `_paq`. This encapsulation is cleaner for React apps.
* **Manual control:** The standard Matomo snippet auto-tracks a page view on load and enables link tracking by default. In this library, those actions are under your control – you call `trackPageView()` when appropriate, and decide whether to enable link tracking. This means a bit more work, but also avoids unwanted or duplicate tracking, especially in SPAs. It aligns with React’s philosophy of explicit actions rather than implicit global behavior.
* **Context-aware:** The React integration makes the tracker instance available via React Context, avoiding reliance on global variables. This means it’s easier to test or to disable tracking in certain parts of the app (for example, you could provide a dummy instance in a test environment or when analytics is off).
* **Feature coverage:** Most of Matomo’s JS tracking features are accessible. Page views, events, site search, goals, and e-commerce are all usable as shown. Custom dimensions are directly supported. Some advanced functions (like content tracking, media analytics, form analytics – which are plugins in Matomo) would require either including those plugin scripts or using `pushInstruction` for specific calls. For example, Matomo Content Tracking can track impressions of elements with certain attributes – to use it, you might manually include Matomo’s content tracking JS and then call those methods via `pushInstruction`. Out of the box, the core library covers the main tracking needs.
* **Updates:** The `@datapunt/matomo-tracker-react` package (and its core js) hasn’t been updated in a while (last published \~4 years ago), but Matomo’s tracking API has remained fairly stable. It does not yet, for instance, have built-in support for Matomo’s newer features like the Heatmap/Session recording or Tag Manager (you would include those separately). If Matomo introduces new tracking functions, you can always call them via `pushInstruction`. For example, if a future Matomo version adds `_paq.push(['newTrackingFeature', ...])`, you can use `pushInstruction('newTrackingFeature', ...)` without waiting for a library update.

## Conclusion and Best Practices

Using `@datapunt/matomo-tracker-react`, you can integrate Matomo analytics into your React or Next.js app in a structured way. To recap the key steps and best practices:

* **Initialize early, but carefully:** Create the Matomo instance at app startup on the client side. Wrap your app with `MatomoProvider` to make the tracker available. If using SSR, guard the initialization to run only in the browser to avoid `window`/`document` errors.
* **Track page views on navigation:** Use `trackPageView()` on initial load and on route changes. For Next.js, implement a listener for route changes or use page-level tracking. Don’t rely on Matomo’s auto page tracking since in SPA it only fires once.
* **Track important events:** Use `trackEvent()` for user interactions that matter (clicks, submissions, etc.). Decide on a naming scheme for Category/Action that suits your analysis. Too many event types can be overwhelming; focus on key interactions that represent success or usage of features.
* **Use custom dimensions for context:** If you have extra context (user roles, content categories, etc.) that would enrich your analytics, use Matomo custom dimensions and send them along with page views or events. This yields more insightful segmentation in reports (e.g., seeing page views by user type).
* **E-commerce tracking:** If applicable, instrument the add-to-cart and order flows with the Matomo e-commerce calls via `pushInstruction`. This will enable e-commerce reports in Matomo (product performances, conversion rates, etc.). Ensure correct sequencing (add items -> cart update -> order) and unique order IDs.
* **Link tracking:** For SPAs, call `enableLinkTracking()` as shown to catch outbound link clicks. This helps you understand where users go when they leave your app (outbound) and track downloads if configured. Remember to disable the default to avoid duplication.
* **User ID:** If your app has login, set the user ID to track cross-device visits for the same user. It’s a powerful feature but handle with care (privacy and logic when user changes status). Always reset on logout.
* **Consent and compliance:** Use the provided hooks to integrate with your consent management. If you need no tracking before consent, leverage `requireConsent`. If you want basic no-cookie tracking before consent, use `requireCookieConsent`. Always be transparent with users about tracking and abide by DNT or opt-outs by utilizing the Matomo functions. Matomo is privacy-friendly and even allows running without cookies (as we configured) which in many jurisdictions can be done without explicit consent (since no personal data is stored) – but confirm your local regulations.
* **Matomo configuration:** Some settings are best done on the Matomo server side or via Matomo’s UI (for example, exclusion of certain IPs, or enabling bot detection). The client library gives you hooks for most, but also consider configuring at the server level where possible (like enabling anonymity features, geolocation, etc., in Matomo itself).
* **Testing:** Use Matomo’s real-time visitor log or debug mode to verify that your tracking calls are registering correctly. In a development environment, you might point to a Matomo dev instance or use a separate siteId to avoid polluting production data.

By following this guide, developers should be able to onboard quickly with `matomo-tracker-react` and implement analytics in a maintainable way. The key is to map what you want to measure (from Matomo’s perspective) to where and how you call the tracking functions in your React code. Because this library closely mirrors Matomo’s own JavaScript API, the Matomo documentation remains a helpful reference for understanding each feature’s behavior – we have effectively covered those features here with a React spin.

With the tracking in place, you can log into your Matomo dashboard and start seeing data: page view counts, unique visitors, events with categories/actions, site search keywords, goal conversions, and e-commerce transactions, all coming from your React app. As a final recommendation, periodically audit your tracking setup as your app evolves to ensure you’re capturing the right data and not introducing any unintended duplicate or missing tracking.

Happy analytics tracking with Matomo and React!

**Sources:** The implementation details and examples above draw from the official Matomo Tracking documentation and the `@datapunt/matomo-tracker-react` package’s own reference materials for accuracy.


- [Matomo Developer: API Reference](https://developer.matomo.org/api-reference)
- [Matomo Developer: Tracking API](https://developer.matomo.org/api-reference/tracking-api)
- [Matomo Developer: Tracking JavaScript API](https://developer.matomo.org/api-reference/tracking-javascript)
- [Matomo Developer: SPA Tracking Guide](https://developer.matomo.org/guides/spa-tracking)
- [Matomo FAQ: Tracking in React Apps](https://matomo.org/faq/new-to-piwik/how-do-i-start-tracking-data-with-matomo-on-websites-that-use-react)
- [npm: @datapunt/matomo-tracker-react – createInstance() usage](https://www.npmjs.com/package/@datapunt/matomo-tracker-react)
- [npm: @datapunt/matomo-tracker-react – Track page view example](https://www.npmjs.com/package/@datapunt/matomo-tracker-react)
- [npm: @datapunt/matomo-tracker-react – Link click tracking](https://www.npmjs.com/package/@datapunt/matomo-tracker-react)
- [npm: @datapunt/matomo-tracker-react – Optional dependencies & disableCookies](https://www.npmjs.com/package/@datapunt/matomo-tracker-react?activeTab=dependencies)
- [npm: @datapunt/matomo-tracker-js – Dependents & usage examples](https://www.npmjs.com/package/@datapunt/matomo-tracker-js?activeTab=dependents)
- [Matomo JavaScript Tracking Guide: Trigger a goal conversion](https://developer.matomo.org/guides/tracking-javascript-guide)
- [Matomo Developer: Tracking JS – Consent handling](https://developer.matomo.org/api-reference/tracking-javascript)
